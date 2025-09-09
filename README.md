# # 🚀 Desafio DIO: Gerenciamento de Instâncias EC2 na AWS

Este repositório documenta minha experiência prática com o gerenciamento de instâncias EC2 na AWS, como parte do desafio proposto pela DIO. Através da construção de uma arquitetura básica, explorei conceitos fundamentais de infraestrutura em nuvem, segurança e alta disponibilidade.

---

## 📌 Objetivo do Projeto

Consolidar os conhecimentos adquiridos sobre EC2, subnets, balanceamento de carga e banco de dados em ambiente AWS, aplicando-os em uma arquitetura funcional e escalável.

---

## 🧠 O que foi aprendido

- Criação e configuração de instâncias EC2
- Organização de subnets públicas e privadas
- Implementação de Elastic Load Balancer (ELB)
- Configuração de RDS Multi-AZ para alta disponibilidade
- Aplicação de Security Groups para controle de acesso
- Noções de gateways de internet

---

## 🏗️ Arquitetura Implementada

A arquitetura proposta segue o padrão de três camadas, distribuída entre duas *Availability Zones* para garantir alta disponibilidade:

- **Subnets Públicas**: Contêm instâncias EC2 (frontend) acessíveis via Internet Gateway.
- **Elastic Load Balancer (ELB)**: Distribui o tráfego entre as instâncias EC2.
- **Subnets Privadas**: Contêm instância RDS Multi-AZ (backend), protegida por Security Group.
- **Security Groups**: Controlam o tráfego entre EC2, RDS e acesso externo.

📷 Diagrama da arquitetura disponível na pasta [`/images`](./images)
<img width="865" height="579" alt="imgEstruturaSimples" src="https://github.com/user-attachments/assets/7b63e1cf-8c49-48e3-b8eb-202322bf2668" />


---

## 🔐 Considerações sobre Segurança e Rotas

Embora o diagrama não inclua explicitamente as tabelas de rotas, compreendo sua importância:

- Subnets públicas devem ter rotas para o **Internet Gateway (IGW)**.
- Subnets privadas podem utilizar **NAT Gateway** para acesso à internet, se necessário.
- A comunicação entre EC2 e RDS depende de rotas internas e regras nos Security Groups.

---

## 🛠️ Ferramentas Utilizadas

- **AWS EC2**
- **AWS VPC**
- **AWS RDS**
- **AWS ELB**
- **GitHub** para documentação e versionamento

---

## 📂 Estrutura do Repositório

```
Gerenciamento-de-Instancias-EC2-na-AWS
|
├── README.md
├── /images
│ └── arquitetura-aws.png
```


---

## 📝 Conclusão

Este desafio foi essencial para reforçar minha compreensão prática sobre infraestrutura na AWS. A documentação aqui presente servirá como referência para futuros projetos e estudos.

---

## 📎 Recursos Complementares

- [Documentação AWS EC2](https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/concepts.html)
- [Guia GitHub Markdown](https://guides.github.com/features/mastering-markdown/)
- [Formação GitHub Certification - GitBook](https://dio.me)

---

## 📬 Contato

Caso queira trocar ideias ou dar feedback sobre este projeto, sinta-se à vontade para me chamar por aqui ou via [LinkedIn](https://www.linkedin.com/in/elainejfmatos/).

