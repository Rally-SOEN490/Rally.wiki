## Estimated Project Costs

The project will prioritize free-tier and open-source technologies to minimize development and hosting costs. The following table provides an estimated budget for the planned technology stack.

| Technology / Service | Purpose | Estimated Cost | Free Tier / Option | Expected Cost |
|---|---|---:|:---:|---:|
| **Expo / React Native** | Mobile application development | $0 | ✓ | **$0** |
| **Node.js + TypeScript** | Backend / REST API | $0 | ✓ | **$0** |
| **Supabase PostgreSQL (planned)** | Database storage accessed through Prisma | $0–$10/month | ✓ | **$0** |
| **Firebase Authentication** | User authentication | $0 | ✓ | **$0** |
| **Cloudflare R2** | Profile photo storage | $0–$5/month | ✓ | **$0–$5** |
| **Render** | Backend / API hosting | $7/month | — | **$7** |
| **Domain Name** *(Optional)* | Custom project URL | ~$15–$25/year | — | **$0–$25** |
| **Total Estimated Cost** | | | | **$0–$30** |

### Cost Assumptions

- The project will use **free tiers wherever possible**.
- **Expo / React Native** and **Node.js / TypeScript** are open-source technologies with no licensing costs.
- **Supabase PostgreSQL** and **Firebase Authentication** are planned to use their available free tiers; hosting and costs remain planning assumptions. The API accesses PostgreSQL through **Prisma**.
- **Cloudflare R2** will use the free tier initially for profile photo storage, with costs only if usage increases.
- **Render** is planned to be used for API hosting. The cheapest production tier is **$7/month**, and should suffice our app's needs.
- A custom domain is **optional** and will only be purchased if required.
- The project is expected to remain within the approximately **$200 project budget**.

AI-use acknowledgment: Codex aligned database terminology with PostgreSQL/Prisma for #185.
