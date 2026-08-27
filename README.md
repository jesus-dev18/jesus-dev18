# Hi, I'm Jesús 👋

**Full-Stack Developer** — backend-leaning, features over design. I like systems that stay correct under concurrency and don't fall over when someone pokes at them sideways.

## What I work with

**Frontend**
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)

**Backend**
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=flat-square&logo=wordpress&logoColor=white)
![PHPUnit](https://img.shields.io/badge/PHPUnit-3776AB?style=flat-square&logo=php&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)

## What I actually spend my time on

Not just shipping features — making sure they hold up:

- **Concurrency correctness** — atomic locks and compare-and-swap patterns so two requests racing for the same resource can't both win, tested by actually reproducing the race (inverted response order, timeouts mid-flight), not just asserting the happy path.
- **API hardening** — treating every external input as hostile by default: server-side revalidation instead of trusting client state, structural checks before trusting upstream responses.
- **Real byte-level validation** — streaming uploads with enforced size limits and content sniffing, not just a `Content-Length` header a client can lie about.
- **Accessibility as a requirement, not a nice-to-have** — explicit ARIA state, not just color/icon-only signals.
- **Durable failure paths** — when a compensating action itself can fail, log-and-hope isn't good enough; it needs a durable record someone can act on.

## Currently

Full-stack development on a WordPress + Next.js/TypeScript platform — WordPress/PHP backend (REST API, PHPUnit), Next.js/React/TypeScript frontend (Vitest).

## Reach me

- 📧 jesussc1821@gmail.com
- 📱 +506 7038-4498
- 💼 [LinkedIn](https://www.linkedin.com/in/jesús-sánchez-castro)
