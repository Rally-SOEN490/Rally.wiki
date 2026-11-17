## Revenue Model

Rally's revenue model has not been decided. The team and our Stakeholder, Chau, are still discussing three options: paid tournament promotions, a fee per player and a subscription for organizers. The tables below work out example figures for each so they can be compared. The prices and quantities are examples not forecasts and all amounts are in Canadian dollars. 

Each model is compared with two hosting costs from the [Budget](Budget) page. The first is $10.01 per month if only the API host is paid. The second is $55.88 per month with a paid database, storage and a domain. It counts only the costs listed on the Budget page, so it leaves out payment fees, taxes, the unpriced items in the Deployment Plan and our own time.

## Model 1: Paid Promotions

Organizers could pay to have their tournaments promoted so that more players see them, through different channels. The first channel would be a featured spot on the home page or other channels like push notifications, email, or SMS. An organizer would pay a price for each promotion, and each channel could have its own price. In these tables one promotion means one tournament shown in the featured spot for a set period, such as a week. The length is an example and is not decided. Revenue is the price times the number of promotions sold in a month.

<img alt="image" src="https://github.com/user-attachments/assets/1f6d03eb-8772-42a4-91e3-db31054fc8f6" />


| Price of one promotion | Promotions per month to cover $10.01 | Promotions per month to cover $55.88 |
|---:|---:|---:|
| $10 | 2 | 6 |
| $20 | 1 | 3 |
| $30 | 1 | 2 |

## Model 2: Fee per Player

The organizer pays Rally a fee for each player in a tournament. MyTeamClick, the market leader for volleyball tournament in Montreal, charges $2 per player per tournament. Revenue is the fee times the players times the tournaments in a month, and the chart shows one tournament.

<img alt="image" src="https://github.com/user-attachments/assets/6bdaf00f-f149-44e4-a94d-3f32325dedda" />

| Fee per player | Players to cover $10.01 | Players to cover $55.88 |
|---:|---:|---:|
| $2 | 6 | 28 |
| $3 | 4 | 19 |
| $5 | 3 | 12 |

## Model 3: Subscription

An organizer pays a monthly plan. It would bring in recurring revenue while organizers stay subscribed. We still need to decide what the plan includes and how to bill it. Revenue is the monthly price times the number of organizers subscribed.

<img alt="image" src="https://github.com/user-attachments/assets/a5411262-e24e-4e17-984f-a94b5d329264" />

| Monthly price | Organizers to cover $10.01 | Organizers to cover $55.88 |
|---:|---:|---:|
| $15 | 1 | 4 |
| $25 | 1 | 3 |
| $40 | 1 | 2 |

## Side by Side

| Model | Example price | To cover $10.01 | To cover $55.88 |
|---|---|---:|---:|
| Paid promotions | $20 per promotion | 1 promotion | 3 promotions |
| Fee per player | $3 per player, one tournament | 4 players | 19 players |
| Subscription | $25 per month | 1 organizer | 3 organizers |

## Assumptions and Limits

- No option is chosen. Prices, promotion channels and how long a promotion lasts are not decided either.
- The prices, fees and quantities are examples. The only outside price we have is the MyTeamClick figure.
- Every model needs a way to collect money from organizers, and Rally has no payment feature. Online registration payments ([#89](https://github.com/Rally-SOEN490/Rally/issues/89), [#282](https://github.com/Rally-SOEN490/Rally/issues/282)) are optional, not committed, and are about teams paying organizers. For now, tournament entry fees are paid outside Rally.
- Costs are the Budget page figures converted to Canadian dollars.
- No revenue has been earned yet.

AI-use acknowledgment: Claude Code helped with the calculations, charts and wording.
