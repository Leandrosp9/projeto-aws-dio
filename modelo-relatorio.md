# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 25/08/2025  
**Empresa:** Abstergo Industries  
**Responsável:** Leandro S. Pereira

---

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado por **Leandro S. Pereira**.  
O objetivo do projeto foi selecionar e implementar 3 serviços AWS para **reduzir custos, aumentar a disponibilidade e melhorar a performance das aplicações da empresa**.

---

## Descrição do Projeto
O projeto de implementação foi dividido em 3 etapas, cada uma com objetivos específicos:

### Etapa 1
- **Nome da ferramenta:** [Amazon EC2](https://aws.amazon.com/ec2/)  
- **Foco da ferramenta:** Computação escalável em nuvem  
- **Caso de uso:** Substituição de servidores físicos por instâncias EC2, permitindo **escalabilidade automática** e redução de custos com manutenção de hardware.  
- **Template de configuração:** [`ec2-setup-template.yml`](database/ec2-setup-template.yml)  
- **Observação:** Configurar Auto Scaling e Elastic Load Balancer para máxima disponibilidade.

### Etapa 2
- **Nome da ferramenta:** [Amazon S3](https://aws.amazon.com/s3/)  
- **Foco da ferramenta:** Armazenamento de objetos na nuvem  
- **Caso de uso:** Centralização do armazenamento de arquivos, backups e logs, permitindo **acesso seguro, alta disponibilidade e redução de custos com servidores de armazenamento locais**.  
- **Template de configuração:** [`s3-buckets-setup.json`](database/s3-buckets-setup.json)  
- **Observação:** Configurar versionamento e políticas de lifecycle para otimizar custos.

### Etapa 3
- **Nome da ferramenta:** [Amazon CloudFront](https://aws.amazon.com/cloudfront/)  
- **Foco da ferramenta:** CDN (Content Delivery Network)  
- **Caso de uso:** Distribuição de conteúdo estático (imagens, vídeos e scripts) para usuários globais com **baixa latência**, melhorando a performance e a experiência do usuário.  
- **Template de configuração:** [`cloudfront-distribution-template.yml`](database/cloudfront-distribution-template.yml)  
- **Observação:** Integrar CloudFront com S3 e habilitar cache otimizado para maior eficiência.

---

## Conclusão
A implementação das ferramentas AWS na **Abstergo Industries** trouxe os seguintes benefícios:  
- Redução de custos com infraestrutura física  
- Maior disponibilidade e escalabilidade das aplicações  
- Melhoria da performance e experiência dos usuários finais  

Recomenda-se a continuidade da utilização dessas ferramentas, além da exploração de **novos serviços AWS**, como [RDS Multi-AZ](https://aws.amazon.com/rds/) e [AWS Lambda](https://aws.amazon.com/lambda/), para otimizar ainda mais os processos internos.

---

## Anexos e Templates
- Manual de uso do [Amazon EC2](https://docs.aws.amazon.com/ec2/)  
- Guia de configuração do [Amazon S3](https://docs.aws.amazon.com/s3/)  
- Documentação do [Amazon CloudFront](https://docs.aws.amazon.com/cloudfront/)  
- Arquivos de template do projeto:
  - `database/ec2-setup-template.yml`
  - `database/s3-buckets-setup.json`
  - `database/cloudfront-distribution-template.yml`
- Prints de configuração e dashboards podem ser incluídos na pasta `/docs/screenshots/`

---

**Assinatura do Responsável pelo Projeto:**  
Leandro S. Pereira
