# Admitigo

**AI-assisted study-abroad application workspace · Product case study**

[Visit the product](https://www.admitigo.com/) · [About the builder](https://github.com/YunxuanSheng)

## The problem

Applying to universities involves school research, personal background information, writing, deadlines, and repeated updates. These activities can become fragmented across documents and tools. Admitigo brings them into a shared application workspace.

## My role

I am the founder and full-stack developer. My work covers product workflows, frontend interfaces, application services, AI integration, and deployment. I use AI coding tools in development and take responsibility for reviewing and validating the resulting product changes.

## Product workflow

1. Organize a student's background and application context.
2. Explore university options and build an application plan.
3. Draft and revise application documents with AI assistance.
4. Track tasks and deadlines as the application progresses.

The product requires an account for its application workspace. AI-generated suggestions require user judgment; they are not admissions guarantees.

## Engineering overview

```mermaid
flowchart LR
    A[Browser workspace] --> B[Next.js application]
    B --> C[Application and document workflows]
    B --> D[AI provider integrations]
    B --> E[Prisma and PostgreSQL]
    B --> F[Usage and credit accounting]
```

The private application uses TypeScript, React, Next.js, Prisma, and PostgreSQL. Supporting work includes authentication, AI usage accounting, payment integrations, and automated release workflows.

## Decisions and tradeoffs

- **Workflow context:** school research, planning, and writing share application context so that users can move between related tasks.
- **AI as assistance:** generated text remains editable and should be checked against the student's actual experience and university requirements.
- **Operational ownership:** authentication, usage accounting, and deployment are part of delivering the product, alongside its interface.
- **Private implementation:** this repository documents the product without distributing application source, customer information, or infrastructure configuration.

## Evidence and current limits

The live product is linked above. This case study was prepared from the private repository and project records in December 2026. It describes implemented product areas, not a claim that every workflow has been independently audited. No user-count, revenue, admissions-outcome, or performance claims are made here.

A short walkthrough using fictional application data and product screenshots is planned. No account credentials or private application documents are supplied in this repository.

## Contact

[Yunxuan Sheng on LinkedIn](https://www.linkedin.com/in/yunxuan-sheng-1aa119241) · [Email](mailto:yunxuansheng@outlook.com)
