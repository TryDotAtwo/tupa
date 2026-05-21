# tupa-repository

Минимальный корневой сайт `https://тупа.рф/`.

- Cloudflare Worker: `tupa-root-site`
- Root custom domain: `xn--80a3aie.xn--p1ai`
- Expert platform remains separate: `https://тупа.рф/expert`

Required GitHub secrets:

- `CLOUDFLARE_ACCOUNT_ID`
- `CLOUDFLARE_API_TOKEN` with `Zone:Zone Read`, `Zone:DNS Edit`, `Account:Workers Scripts Edit`, and account access for Workers.
