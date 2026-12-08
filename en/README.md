# JavaScript One

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-6b7280?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-1D4ED8?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/javascript-one"><img src="../docs/covers/javascript-one.jpg" alt="Capa JavaScript One" width="280"></a>
</p>


From the first `console.log` to a dashboard in production. The book builds the UI that consumes an API — the other side of the catalog Java, Python and PHP expose.

<p align="center">
  <a href="https://www.pensarbem.com.br/javascript-one"><img src="https://img.shields.io/badge/Preview-Pensar_Bem-009739?style=for-the-badge" alt="Preview"></a>
  <a href="https://www.amazon.com.br/dp/B0HG65GXJ8"><img src="https://img.shields.io/badge/Amazon-buy-FF9900?style=for-the-badge" alt="Amazon"></a>
</p>

## Architecture

```mermaid
flowchart LR
  UI[Painel JS] --> API[API REST]
  API --> DB[(Banco)]
```


## Run this

The book is at pensarbem.com.br. This folder is the lab: code from each page, in chapter order. Open `../pt`, build the image, start a shell.

```bash
cd ../pt
docker build -t book .
docker run --rm -it -v "${PWD}:/projeto" book bash
```

In PowerShell the volume is `"${PWD}:/projeto"`. If `projeto-final/` (or `projeto/`) is there, that is the system at the last chapter.


Portuguese sources are in [`pt/`](../pt/). `capitulos/` follows the book. `projeto-final/`, if it's there, is the system at the last chapter.

## How this book connects

- **[Python One](../../python-one/en/README.md)** — a REST API this dashboard could call
- **[Java One](../../java-one/en/README.md)** — same idea, in Spring
- **[PHP One](../../php-one/en/README.md)** — same idea, in Laravel

## License

Companion code is MIT (Thiago Nogueira / Editora Pensar Bem). Book text, covers and art belong to the publisher.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [technology catalog](https://www.pensarbem.com.br/tecnologia)
