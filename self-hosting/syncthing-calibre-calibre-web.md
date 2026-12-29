# Biblioteca de ebooks self-hosted no Raspberry Pi: Syncthing + Calibre + Calibre-Web

Este tutorial mostra como montar sua própria "nuvem de ebooks" em casa, usando um Raspberry Pi, e acessá-la de um leitor e-ink (ex.: Onyx BOOX) pela rede local — sem depender de serviços de terceiros.

A ideia central: você continua **organizando sua biblioteca no Calibre desktop** como sempre fez, o **Syncthing** espelha essa biblioteca para o Raspberry Pi, e o **Calibre-Web** publica ela 24/7 para o seu leitor baixar os livros via **OPDS**.

---

## O que é cada ferramenta

- **Syncthing** — sincronizador de arquivos ponto a ponto (P2P). Mantém uma pasta idêntica entre duas ou mais máquinas, nos dois sentidos, sem servidor central e sem nuvem de terceiros. Aqui, ele leva a biblioteca do seu PC para o Raspberry Pi.
- **Calibre** — o gerenciador de ebooks de referência (desktop). Organiza a coleção, edita metadados em massa e converte formatos (EPUB, MOBI, etc.). A "biblioteca" do Calibre é uma pasta autocontida com um arquivo `metadata.db` + subpastas dos livros.
- **Calibre-Web** — aplicação web leve que **publica** uma biblioteca Calibre já existente. Dá uma interface no navegador para procurar, ler e baixar os livros, e expõe um feed **OPDS**. Não substitui o Calibre desktop para curadoria — ele só serve a biblioteca.
- **OPDS** (*Open Publication Distribution System*) — padrão **aberto e universal** para catálogos de ebooks, construído sobre Atom/XML + HTTP. Funciona como um "RSS de livros": qualquer leitor compatível (KOReader, Librera, FBReader...) navega e baixa de qualquer servidor compatível.

---

## Arquitetura

```mermaid
flowchart LR
    A["Calibre Desktop<br/>(PC / Linux Mint)"] -->|curadoria| B[("Biblioteca Calibre<br/>metadata.db + livros")]
    B -->|Syncthing| C[("Mesma biblioteca<br/>no Raspberry Pi")]
    C --> D["Calibre-Web<br/>porta 8083"]
    D -->|"OPDS (/opds)"| E["Leitor e-ink<br/>(BOOX via KOReader/Librera)"]
```

---

## Pré-requisitos

- Um Raspberry Pi (este guia assume **DietPi**, mas serve para Raspberry Pi OS com ajustes mínimos).
- Um PC onde você já usa o Calibre desktop (aqui, Linux Mint).
- Um leitor e-ink baseado em Android (ex.: Onyx BOOX) com um app leitor que fale OPDS.
- Todos na **mesma rede local (LAN)**.
- Nos exemplos: IP do Raspberry Pi = `192.168.1.100` (**troque pelo seu**).

---

## Passo 1 — Syncthing (espelhar a biblioteca para o Pi)

### 1.1 Instalar no Raspberry Pi (DietPi)

```bash
dietpi-software
```
Vá em *Browse/Search Software*, procure **Syncthing** e instale. A interface web fica em:

```
http://192.168.1.100:8384
```

> Se a página não abrir pela rede, a GUI do Syncthing pode estar presa no localhost. Ajuste o *GUI Listen Address* para `0.0.0.0:8384` nas configurações do próprio Syncthing.

### 1.2 Instalar no PC (Linux Mint / Ubuntu)

```bash
sudo apt install syncthing
systemctl --user enable --now syncthing.service
```
A interface web do PC fica em `http://127.0.0.1:8384`.

### 1.3 Parear os dois aparelhos

1. Na web do **Raspberry Pi** → *Actions* → *Show ID* → copie o **Device ID**.
2. Na web do **PC** → *Add Remote Device* → cole o Device ID do Pi → *Save*.
3. Volte na web do **Pi** → aceite o convite de conexão que aparece.

### 1.4 Compartilhar a pasta da biblioteca Calibre

> Dica: se quiser renomear/mover a pasta da biblioteca, faça isso **antes** — no Calibre desktop, botão *Calibre Library → Switch/create library… → Move current library to the new location*.

1. Na web do **PC** → *Add Folder* → aponte para a **pasta da biblioteca Calibre** (a que contém o `metadata.db`) → aba *Sharing* → marque o **Raspberry Pi** → *Save*.
2. Na web do **Pi** → aceite a pasta compartilhada → escolha o caminho local onde ela ficará no Pi → *Save*.

Pronto: a biblioteca agora existe também no Pi e se mantém sincronizada.

---

## Passo 2 — Calibre-Web no Raspberry Pi

O Calibre-Web **não** está no dietpi-software, e instalar o Calibre completo no Pi costuma travar por dependências pesadas de Qt. O caminho leve é instalar o Calibre-Web via **pip** num ambiente virtual.

### 2.1 Instalar

```bash
sudo apt install -y python3-venv python3-pip
python3 -m venv /mnt/dietpi_userdata/calibre-web
/mnt/dietpi_userdata/calibre-web/bin/pip install --upgrade pip
/mnt/dietpi_userdata/calibre-web/bin/pip install calibreweb
```

Teste rápido:

```bash
/mnt/dietpi_userdata/calibre-web/bin/cps
```
A interface abre em `http://192.168.1.100:8083` (login inicial: `admin` / `admin123`). Confirmado que abre, `Ctrl+C`.

### 2.2 Rodar 24/7 como serviço (systemd)

```bash
sudo tee /etc/systemd/system/calibre-web.service > /dev/null <<'EOF'
[Unit]
Description=Calibre-Web
After=network.target

[Service]
Type=simple
User=dietpi
ExecStart=/mnt/dietpi_userdata/calibre-web/bin/cps
WorkingDirectory=/mnt/dietpi_userdata/calibre-web
Restart=on-abnormal

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now calibre-web
```

> Ajuste `User=` para o **mesmo usuário que roda o Syncthing** (normalmente `dietpi`), para não dar erro de permissão na pasta da biblioteca.

### 2.3 Configurar

1. Abra `http://192.168.1.100:8083` e entre com `admin` / `admin123`.
2. No assistente, em *Location of Calibre database*, aponte para a **pasta sincronizada** (a que tem o `metadata.db`).
3. **Troque a senha do admin** (o padrão é público).
4. O feed OPDS fica em `http://192.168.1.100:8083/opds`.

---

## Passo 3 — Acessar no leitor (BOOX) via OPDS

Como é OPDS, use um app leitor que fale o padrão. Exemplo com **KOReader**:

1. Entre no **File Manager** (o menu OPDS só aparece aí, não com um livro aberto).
2. Toque no topo da tela → ícone de **lupa** 🔍 → **OPDS Catalog**.
3. Toque no **＋** (canto superior) e preencha:
   - **Nome:** Calibre-Web
   - **URL:** `http://192.168.1.100:8083/opds`
   - **Usuário / Senha:** os do Calibre-Web.
4. Abra o catálogo, navegue a coleção e baixe o livro.

Alternativas de app: **Librera** e **FBReader** (mesma configuração de OPDS).

---

## Observações importantes

- **Não edite a biblioteca nos dois lados ao mesmo tempo.** O `metadata.db` é um SQLite; deixe o Calibre desktop como dono da curadoria e o lado do Pi mais para leitura, para o Syncthing não gerar conflito.
- **Conversão de formato não vem no Calibre-Web.** Para browse/download via OPDS não é necessária; se quiser converter no servidor, aí precisaria do binário `ebook-convert` do Calibre (pesado no Pi). Como a conversão é feita no desktop, normalmente nem é preciso.
- **O caminho do feed é `/opds`** no fim da URL — `:8083` sozinho abre a interface web, não o catálogo.
- Tudo aqui é **rede local**. Para acesso pela internet, coloque HTTPS/reverse proxy na frente.
