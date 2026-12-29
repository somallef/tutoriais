# tutoriais

Coleção de tutoriais sobre vários assuntos, organizados por tema. Comecei pelo self-hosting em Raspberry Pi (DietPi).

## Tutoriais

### Self-hosting

- **[Syncthing + Calibre + Calibre-Web](self-hosting/syncthing-calibre-calibre-web.md)** — biblioteca de ebooks (EPUB/MOBI) organizada no Calibre desktop, sincronizada para o Pi e publicada via OPDS.
- **[Syncthing + rclone WebDAV](self-hosting/syncthing-rclone-webdav.md)** — pasta de PDFs e revistas (layout fixo) servida via WebDAV para o cliente nativo do leitor.

## Qual usar?

| | Calibre-Web (OPDS) | rclone WebDAV |
|---|---|---|
| Melhor para | Livros (EPUB/MOBI) | PDFs e revistas (layout fixo) |
| Organização | Biblioteca com capa/metadado/busca | Pasta de arquivos crua |
| Acesso no leitor | App OPDS (KOReader, Librera) | Cliente WebDAV nativo |
| Peso/setup | Maior | Mínimo |

Os dois podem rodar em paralelo no mesmo Raspberry Pi.
