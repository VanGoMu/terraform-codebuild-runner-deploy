# Prueba: Terraform desde GitHub con CodeBuild como runner

Despliega una EC2 pequeña en **una cuenta de AWS**. Los jobs de GitHub Actions no corren en las máquinas de GitHub: corren en
CodeBuild, dentro de tu VPC. Cada `apply` espera a que alguien lo apruebe y aplica exactamente el plan aprobado.

```mermaid
sequenceDiagram
  actor P as Persona
  participant G as GitHub
  participant C as CodeBuild en la VPC
  participant S as Bucket S3
  participant A as AWS
  P->>G: merge a main
  G->>C: webhook, job plan en cola
  Note over C: arranca un runner, asume terraform-plan
  C->>A: terraform plan
  C->>S: guarda tfplan
  C-->>G: logs y huella SHA-256
  G-->>P: pide aprobación
  P->>G: Approve and deploy
  G->>C: webhook, job apply en cola
  Note over C: arranca otro runner, asume terraform-apply
  S->>C: descarga tfplan y comprueba la huella
  C->>A: terraform apply tfplan
  C-->>G: logs y resultado
```

**Coste:** unos céntimos. CodeBuild cobra 0,005 USD por minuto y cada job tarda 2 o 3 minutos. La EC2 `t4g.micro` cuesta
0,0092 USD por hora mientras exista. No se cuenta la NAT, que la VPC ya debe tener.

## Qué hay en el repositorio

| Ruta | Qué es |
|---|---|
| `bootstrap/account-baseline.yaml` | lo que tiene que existir antes: proveedor OIDC de GitHub, bucket de state y roles `terraform-plan` y `terraform-apply` |
| `platform/github-runner/` | el runner: proyecto de CodeBuild en la VPC, webhook, rol y security group |
| `stacks/app/` | la prueba: una EC2 sin IP pública ni puertos abiertos |
| `accounts/dev.*` | los valores de la cuenta |
| `.github/workflows/terraform.yml` | plan, aprobación y apply; lo usan los otros dos |
| `.github/workflows/platform.yml` | crea el runner; corre en una máquina de GitHub, porque el runner aún no existe |
| `.github/workflows/app.yml` | despliega la EC2 en el runner de CodeBuild |

## Requisitos

- **AWS:** credenciales de administrador en la AWS CLI v2, con la región configurada. Una VPC con al menos una **subred privada que
  salga a Internet por una NAT**. La subred tiene que ser de la propia cuenta: CodeBuild no admite VPC compartidas.
- **GitHub:** un repositorio **privado**. La aprobación obligatoria necesita **GitHub Enterprise**. Con Pro o Team la prueba funciona
  igual, pero el `apply` no se detiene a esperar a nadie.
- **Herramientas:** `git`, `gh` con sesión iniciada y Terraform 1.17.3. Terraform solo hace falta en local para limpiar.

En los comandos, cambia `ORG/REPO` por tu organización o usuario y el nombre del repositorio. Todos se lanzan desde la raíz del
repositorio.

## 1. Crear el repositorio en GitHub

Sin subir nada todavía:

```bash
git branch -M main
gh repo create ORG/REPO --private --source . --remote origin
```

## 2. Crear la base en la cuenta

El rol de GitHub solo se puede asumir desde este repositorio. El identificador exacto se lee de GitHub:

```bash
SUB=$(gh api repos/ORG/REPO/actions/oidc/customization/sub --jq .sub_claim_prefix)
echo "$SUB"    # repo:ORG/REPO, o un formato con IDs en repos nuevos
```

¿La cuenta ya tiene el proveedor OIDC de GitHub? Solo puede haber uno:

```bash
aws iam list-open-id-connect-providers --output text | grep -c token.actions.githubusercontent.com
```

Si sale `0`, crea la base así. Si sale `1`, añade `CreateOidcProvider=false` al final del comando:

```bash
aws cloudformation deploy --stack-name terraform-baseline \
  --template-file bootstrap/account-baseline.yaml --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides GitHubSubject="$SUB" EnvironmentName=dev
```

## 3. Conectar CodeBuild con GitHub

```bash
CONNECTION_ARN=$(aws codeconnections create-connection --provider-type GitHub \
  --connection-name github --query ConnectionArn --output text)
```

La conexión nace en estado pendiente y hay que autorizarla en la consola:

1. Abre *Developer Tools → Settings → Connections* y elige `github`.
2. Pulsa *Update pending connection*, luego *Install a new app*, y elige el repositorio.
3. Pulsa *Connect*.

Comprueba que ha quedado lista:

```bash
aws codeconnections get-connection --connection-arn "$CONNECTION_ARN" \
  --query Connection.ConnectionStatus --output text      # AVAILABLE
```

## 4. Rellenar los valores de la cuenta

Cambia `VPC_ID` y `SUBNETS` por los tuyos. Las subredes van entre comillas y separadas por comas:

```bash
VPC_ID=vpc-0123456789abcdef0
SUBNETS='"subnet-0aaaaaaaaaaaaaaaa", "subnet-0bbbbbbbbbbbbbbbb"'
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGION=$(aws configure get region)
REPO_URL=$(gh repo view --json url --jq .url).git

sed -i \
  -e "s|__ACCOUNT_ID__|$ACCOUNT_ID|g" -e "s|__REGION__|$REGION|g" \
  -e "s|__VPC_ID__|$VPC_ID|g" -e "s|__SUBNET_IDS__|$SUBNETS|g" \
  -e "s|__REPO_URL__|$REPO_URL|g" -e "s|__CONNECTION_ARN__|$CONNECTION_ARN|g" \
  accounts/* .github/workflows/*.yml

grep -rn __ accounts .github    # no debe salir nada
```

## 5. Crear el environment de aprobación

**Con GitHub Enterprise**, con un aprobador. El `id` sale de `gh api users/TU_USUARIO --jq .id`. `prevent_self_review` queda a
`false` para que puedas aprobar tú mismo en la prueba:

```bash
gh api -X PUT repos/ORG/REPO/environments/dev --input - <<'JSON'
{"reviewers": [{"type": "User", "id": 1234567}], "prevent_self_review": false}
JSON
```

Después, en *Settings → Environments → dev*, desmarca *Allow administrators to bypass configured protection rules*.

**Con Pro o Team**, el environment sin aprobador:

```bash
gh api -X PUT repos/ORG/REPO/environments/dev
```

## 6. Subir el código y crear el runner

```bash
git add -A && git commit -m "Terraform con CodeBuild como runner" && git push -u origin main
```

El push lanza dos workflows:

- **`app` se queda en cola**, porque el runner todavía no existe. Cancélalo:

  ```bash
  gh run cancel "$(gh run list --workflow app.yml --limit 1 --json databaseId --jq '.[0].databaseId')"
  ```

- **`platform`** calcula el plan del runner. En *Actions → platform*, abre el job `plan`: debe crear el proyecto `runner-dev`, su
  rol, el security group, el log group, la credencial y el webhook. Pulsa *Review deployments* y aprueba.

Cuando termine, el webhook tiene que existir:

```bash
aws codebuild batch-get-projects --names runner-dev --query 'projects[0].webhook.filterGroups'
```

## 7. Desplegar la EC2 desde el runner

```bash
gh workflow run app.yml --ref main
```

1. Mira el job `plan`. Abajo debe decir `Plan: 1 to add`, y en *CodeBuild → runner-dev → Build history* debe haber aparecido un
   build.
2. Aprueba en *Review deployments*. Arranca otro build, que aplica el plan.
3. Comprueba la instancia:

   ```bash
   aws ec2 describe-instances --filters Name=tag:Name,Values=terraform-test Name=instance-state-name,Values=running \
     --query 'Reservations[].Instances[].[InstanceId,SubnetId,PrivateIpAddress]' --output text
   ```

4. Comprueba que los builds corrieron dentro de la VPC:

   ```bash
   BUILD=$(aws codebuild list-builds-for-project --project-name runner-dev --query 'ids[0]' --output text)
   aws codebuild batch-get-builds --ids "$BUILD" --query 'builds[0].vpcConfig.[vpcId,subnets]'
   ```

## 8. Probar el flujo con un pull request

Ahora sí, protege `main`:

```bash
gh api -X PUT repos/ORG/REPO/branches/main/protection --input - <<'JSON'
{"required_pull_request_reviews": {"required_approving_review_count": 0},
 "enforce_admins": true, "required_status_checks": null, "restrictions": null}
JSON
```

Cambia el nombre de la instancia y abre un pull request:

```bash
git switch -c rename
sed -i 's/Name = "terraform-test"/Name = "terraform-test-2"/' stacks/app/main.tf
git commit -am "Renombra la EC2" && git push -u origin rename
gh pr create --fill
```

En el pull request solo corre `plan`, también en CodeBuild, y debe mostrar `1 to change`. Mézclalo con `gh pr merge --squash`:
`main` vuelve a calcular el plan, espera tu aprobación y lo aplica.

**Prueba también el rechazo.** Lanza `gh workflow run app.yml --ref main` y pulsa *Reject*: no se aplica nada, y en CodeBuild solo
aparece el build del plan.

## Si algo falla

| Síntoma | Causa probable |
|---|---|
| El job se queda en cola, sin build en CodeBuild | el runner no existe, la conexión no está `AVAILABLE`, o el `runs-on` no coincide con `runner-dev` |
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | el `sub` no coincide: repite el paso 2 con el valor que devuelve `gh api` |
| `apply` falla con `AccessDenied` y `plan` no | el job no tiene el environment `dev`, o no viene de `main` |
| El build falla al crear la interfaz de red, o no descarga nada | la subred no sale a Internet por una NAT, o es de una VPC compartida |
| `Saved plan is stale` | algo cambió el state después del plan: relanza el workflow |
| `sha256sum` dice `FAILED` | el `tfplan` de S3 no es el que se aprobó: no se aplica, y está bien que falle |
| El `apply` se lanza sin esperar | el repo no tiene Enterprise, o el environment no tiene aprobador |

## Limpiar

Con las credenciales de administrador y las variables del paso 4, primero lo que ha creado Terraform: la EC2 y después el runner.

```bash
for stack in stacks/app platform/github-runner; do
  terraform -chdir="$stack" init -backend-config="$PWD/accounts/dev.s3.tfbackend"
  terraform -chdir="$stack" destroy -var-file="$PWD/accounts/dev.tfvars"
done

aws codeconnections delete-connection --connection-arn "$CONNECTION_ARN"
aws cloudformation delete-stack --stack-name terraform-baseline
aws cloudformation wait stack-delete-complete --stack-name terraform-baseline
```

El bucket `tfstate-<cuenta>-<región>` se conserva a propósito para no perder el state. Para borrarlo, en la consola de S3 elígelo, pulsa
*Empty* y luego *Delete*. Si quieres, borra también el repositorio: `gh repo delete ORG/REPO`.
