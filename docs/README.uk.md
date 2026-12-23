# Perihelion — скринер пулів Meteora

Безкоштовний скринер пулів **Meteora DLMM** і **DAMM v2** на Solana.

Більшість скринерів показують, що пройшло. Perihelion показує **чому решту відсіяно** — кожен відхилений пул зберігає причину, а не просто «не підходить».

**Сайт:** https://perihelion.tradescout.trade/?utm_source=github&utm_medium=directory&utm_campaign=readme_uk

## Що вміє

- 18 налаштовуваних контролів (пороги й перемикачі) і 8 твердих перевірок.
- Причина відсіву для кожного пулу: чорний список, quote-актив, аномалія TVL/MCap, freeze authority, неверифікований клон, оцінка RugCheck, активний планувальник комісій, wash-обсяг.
- Календар виплат RWA — дивіденди рухають ціну і виводять LP-позицію з діапазону.
- Telegram-алерти для пулів, що почали проходити твої пороги.
- Вбудований свап через Jupiter: перевірка пулу й дія — один потік.
- Гаманець для перегляду не потрібен. Інтерфейс EN / UK.

Повний довідник фільтрів — англійською: [`docs/FILTERS.md`](docs/FILTERS.md).

## Посилання

| | |
|---|---|
| Скринер | https://perihelion.tradescout.trade/?utm_source=github&utm_medium=directory&utm_campaign=readme_uk |
| Гайди (DLMM, DAMM v2) | https://meteora.tradescout.trade/?utm_source=github&utm_medium=directory&utm_campaign=guides_uk |
| Telegram EN | https://t.me/perihelion_lp |
| Telegram UA | https://t.me/perihelion_ua |

## Що це за репозиторій

Документація, довідник фільтрів, changelog і **канал фідбеку**. Коду застосунку тут немає — скринер хоститься окремо.

## Фідбек

Найкорисніше, що можна повідомити: **який фільтр відсіює пули, які ти реально взяв би, і чому.** Саме так калібруються пороги.

- Issue → *Filter feedback*.
- Або в Telegram-каналі.

## Дисклеймер

Не фінансова порада. LP-позиція в пулі, що пройшов фільтри, все одно може втратити гроші через impermanent loss. Дані: Meteora DLMM / DAMM v2 Data API, RugCheck, Finnhub, Telegram Bot API.
