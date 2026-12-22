<!-- Arquivo para: Marllon-A-TI/Marllon-A-TI/README.md (substitui o atual, só após o "Aprovado") -->

# Marllon Araújo de Oliveira

**Engenheiro de Software Python · Backend & Full-Stack · Segurança de Aplicações**
Itaboraí – RJ, Brasil · [erpfluxo.com.br](https://erpfluxo.com.br) · marllon.araujo.ti@gmail.com

Criei e opero sozinho o **Ecossistema Fluxo**, um ERP SaaS multi-vertente em produção para o comércio de bairro. Cuido do produto de ponta a ponta: arquitetura, backend, PWAs, instalador desktop Windows, serviços serverless no Google Cloud, segurança e qualidade.

---

## Ecossistema Fluxo, em produção

- **4 ofertas comerciais:** Pet Shop & Casa de Ração, Banho & Tosa, Hortifrúti & Mercearia, Perfumaria & Cosméticos
- **5 PWAs:** App Banho & Tosa, App do Dono (multi-lojas), Catálogo Online, Portal do Contador, Portal de Parceiros
- **Demos ao vivo:** [Pet Shop](https://erpfluxo.com.br/demo/petshop/) · [Banho & Tosa](https://erpfluxo.com.br/demo/banho-tosa/) · [Perfumaria](https://erpfluxo.com.br/demo/perfumaria/)
- **Estudo de caso de arquitetura (sem código do produto):** [fluxo-arquitetura-case](https://github.com/Marllon-A-TI/fluxo-arquitetura-case)

### Arquitetura em alto nível

```mermaid
flowchart LR
    subgraph Loja["Loja (Windows)"]
        APP["App local<br/>Python + Django + Waitress"]
        DB[("SQLite WAL")]
        LAN["Outros aparelhos<br/>Modo Rede Local (QR Code)"]
        APP --- DB
        LAN -- rede da loja --> APP
    end
    subgraph Nuvem["Google Cloud (serverless)"]
        RUN["Serviços no Cloud Run"]
        FS[("Firestore")]
        GCS[("Cloud Storage")]
        RUN --- FS
        RUN --- GCS
    end
    PWA["PWAs<br/>Dono · Catálogo · Contador · Parceiros · Banho & Tosa"]
    APP -- "sincroniza quando há internet" --> RUN
    PWA --> RUN
```

A loja vende mesmo sem internet. Quando a conexão volta, o app local sincroniza com a nuvem.

## Destaques de engenharia

| Área | O que foi feito |
|---|---|
| **Arquitetura** | Núcleo compartilhado versionado (`fluxo-core`) que isola regras por vertente sem duplicar código |
| **Offline-first** | Python 3.12 embeddable + Waitress + SQLite WAL no balcão; Modo Rede Local por QR Code |
| **Dinheiro** | 100% `Decimal`/centavos (zero `float`); proteção atômica anti-TOCTOU testada com 30 threads simultâneas |
| **Pagamentos** | Webhooks idempotentes; Pix EMV offline e Pix dinâmico multi-provedor com fallback |
| **Criptografia** | Licenças e atualizações assinadas com Ed25519 (cerimônia offline, anti-rollback); cofre via Windows DPAPI; backups cifrados |
| **AppSec** | CSP estrita, CORS fechado; defesas contra XSS, CSRF, SSRF, XXE, Formula Injection, Zip-Bomb, Path Traversal e IDOR |
| **Supply chain** | Inno Setup + bytecode + SHA-256; Docker por digest `@sha256` e `--require-hashes` |
| **Qualidade** | Mais de 1.500 testes automatizados (unitários, integração, regressão, PWA e validação visual headless) |

## Stack

`Python` `Django` `SQLite` `PostgreSQL` `MySQL` `Google Cloud Run` `Firestore` `Cloud Storage` `Docker` `PWA` `HTML/CSS/JS` `Waitress` `Inno Setup` `Git`

## Formação

Bacharelado em Ciência da Computação (Anhanguera, EAD, em andamento) · Curso completo de Python (Otávio Miranda) · Machine Learning & Data Science (Jose Portilla, em andamento)

---

O código do Fluxo é proprietário e fica em repositório privado. Este perfil mostra apenas arquitetura e decisões técnicas públicas.
