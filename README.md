# framefrog-infra-network-eks

Terraform da rede e do cluster Kubernetes do FrameFrog: VPC, NAT, **EKS**, **Karpenter** e os
add-ons de que os serviços dependem. Faz parte da **camada efêmera**: sobe para testar e
gravar, e é destruída manualmente depois.

> **Status:** repositório inicializado. Código será gerado na Construction (AI-DLC).
> Detalhes marcados como *proposta* serão confirmados na Inception.
> Documentação geral: [framefrog-docs](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-docs).

## Recursos

| Recurso | Uso |
|---|---|
| VPC | Subnets privadas (serviços, bancos) e públicas (NAT) em 2 AZs |
| NAT Gateway | Saída dos pods (com IP fixo, usado na allowlist do MongoDB Atlas) |
| EKS | Control plane gerenciado, `us-east-1` |
| Node group inicial | Pequeno, On-Demand, para os componentes do sistema |
| Karpenter | NodePools: **Spot** para o `processor-service`, **On-Demand** para o resto |
| AWS Load Balancer Controller | Liga os Services aos NLBs internos (TargetGroupBinding) |
| External Secrets Operator | Secrets Manager → Secrets do Kubernetes |
| metrics-server | Métricas para o **HPA por CPU** |
| kube-prometheus-stack | Prometheus + Grafana com dashboards de negócio e de infraestrutura |
| OpenTelemetry Collector | Traces e logs para o New Relic |
| Namespaces | Um por serviço, com ServiceAccounts ligadas a roles IAM (IRSA/Pod Identity) |

## Segurança

- Nós e pods apenas em subnets privadas, sem IP público.
- Endpoint da API do EKS com acesso restrito; autenticação por IAM (access entries).
- Uma role IAM por serviço, com privilégio mínimo.
- Secrets do Kubernetes criptografados com KMS.

## Estrutura (proposta)

```text
terraform/
├── vpc.tf  eks.tf  karpenter.tf  addons.tf  observability.tf  iam-irsa.tf
├── variables.tf
└── outputs.tf
```

Ordem de aplicação da camada efêmera: `infra-storage` (base, já existe) → **network-eks** →
`infra-database` → `infra-messaging` → `infra-gateway` → `identity` → serviços.

## Custo

Principal custo do projeto: control plane do EKS (~US$ 0,10/h), NAT (~US$ 0,045/h) e nós.
Por isso a camada é destruída após cada sessão de teste.

## CI/CD

- **PR**: `fmt`, `validate`, Checkov/tfsec, `plan`.
- **`master`**: `apply`.
- **Workflow manual `destroy`**: destrói a camada efêmera (na ordem inversa). Não há destroy
  automático — os alertas do AWS Budgets são o único aviso.
