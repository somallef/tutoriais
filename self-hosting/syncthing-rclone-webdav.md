# Servir PDFs e revistas via WebDAV no Raspberry Pi: Syncthing + rclone

Este tutorial mostra como disponibilizar uma pasta de PDFs e revistas do seu Raspberry Pi para um leitor e-ink (ex.: Onyx BOOX) pela rede local, usando **WebDAV** — acessível pelo cliente WebDAV nativo do leitor, sem app extra.

É a abordagem ideal para conteúdo de **layout fixo** (revista, quadrinho, PDF), que lê melhor no leitor nativo do e-reader do que convertido. A pasta é mantida em sincronia pelo **Syncthing** e publicada em modo somente-leitura pelo **rclone**.

---

## O que é cada ferramenta

- **Syncthing** — sincronizador de arquivos ponto a ponto (P2P). Mantém uma pasta idêntica entre máquinas, nos dois sentidos, sem nuvem de terceiros. Aqui, mantém sua pasta de revistas/PDFs igual entre o PC e o Raspberry Pi.
- **WebDAV** (*Web Distributed Authoring and Versioning*) — extensão do protocolo HTTP que transforma um servidor web em um "disco de rede": além de baixar, permite listar, criar e mover arquivos remotamente. É um padrão **aberto**; qualquer cliente que fale WebDAV conecta. Funciona sob demanda (você navega e baixa), não como espelhamento automático.
- **rclone** — ferramenta de linha de comando para gerenciar arquivos em dezenas de armazenamentos remotos. Entre outras coisas, o comando `rclone serve webdav` publica **qualquer pasta local** como um servidor WebDAV, com um único comando.

---

## Arquitetura

```mermaid
flowchart LR
    A["PDFs / Revistas<br/>(PC / Linux Mint)"] -->|Syncthing| B[("Mesma pasta<br/>no Raspberry Pi (HD)")]
    B --> C["rclone serve webdav<br/>porta 8200 · read-only"]
    C -->|WebDAV| D["Leitor e-ink<br/>(BOOX, cliente WebDAV nativo)"]
```

---

## Pré-requisitos

- Um Raspberry Pi (este guia assume **DietPi**).
- Um PC onde ficam os arquivos originais (aqui, Linux Mint).
- Um leitor e-ink com cliente WebDAV nativo (ex.: Onyx BOOX).
- Todos na **mesma rede local (LAN)**.
- Nos exemplos: IP do Raspberry Pi = `192.168.1.100` (**troque pelo seu**).

---

## Passo 1 — Syncthing (manter a pasta sincronizada)

Se você já usa o Syncthing, apenas adicione a pasta de revistas/PDFs como um novo folder compartilhado entre o PC e o Pi. Resumo da configuração inicial:

### 1.1 Instalar

No **Raspberry Pi (DietPi)**:
```bash
dietpi-software   # Browse/Search Software → Syncthing → Install
```
Interface web: `http://192.168.1.100:8384`

No **PC (Linux Mint / Ubuntu)**:
```bash
sudo apt install syncthing
systemctl --user enable --now syncthing.service
```
Interface web: `http://127.0.0.1:8384`

### 1.2 Parear e compartilhar

1. Web do **Pi** → *Actions → Show ID* → copie o **Device ID**.
2. Web do **PC** → *Add Remote Device* → cole o ID → *Save*.
3. Web do **Pi** → aceite a conexão.
4. Web do **PC** → *Add Folder* → aponte para a pasta de revistas/PDFs → *Sharing* → marque o Pi → *Save*.
5. Web do **Pi** → aceite a pasta → escolha o caminho local no Pi → *Save*.

> O caminho (path) é **por dispositivo**: você pode renomear a pasta só no Pi sem afetar o PC. Se renomear, faça com o folder **pausado**, renomeie no disco, atualize o *Folder Path* na config e dê *Resume*.

---

## Passo 2 — Servidor WebDAV com rclone no Raspberry Pi

### 2.1 Instalar

```bash
sudo apt install -y rclone
```

### 2.2 Testar

```bash
rclone serve webdav "/caminho/da/pasta/revistas/" --addr :8200 --user SEU_USUARIO --pass SUA_SENHA --read-only
```
Abra `http://192.168.1.100:8200/` no navegador para confirmar que lista os arquivos; depois `Ctrl+C`.

> Portas comuns já usadas em setups de media center: `8384` (Syncthing), `8083` (Calibre-Web), `8096` (Jellyfin). Por isso o exemplo usa `8200`.

### 2.3 Rodar 24/7 como serviço (systemd)

> **Atenção a caminhos com espaço:** no `ExecStart` do systemd a barra-invertida (`\ `) **não** é tratada como no shell. Envolva o caminho em **aspas duplas**.

```bash
sudo tee /etc/systemd/system/webdav-revistas.service > /dev/null <<'EOF'
[Unit]
Description=WebDAV pasta revistas (rclone)
After=network.target

[Service]
Type=simple
User=dietpi
ExecStart=/usr/bin/rclone serve webdav "/caminho/da/pasta/revistas/" --addr :8200 --user SEU_USUARIO --pass SUA_SENHA --read-only
Restart=on-abnormal

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now webdav-revistas
systemctl status webdav-revistas
```

> Alterou o arquivo do serviço depois? Sempre rode `sudo systemctl daemon-reload` antes do `restart`, senão o systemd usa a versão em cache.

Ajuste `/caminho/...`, `SEU_USUARIO`, `SUA_SENHA` e o `User=` (o mesmo que roda o Syncthing). Confirme `active (running)` no status.

---

## Passo 3 — Acessar no leitor (BOOX)

1. No cliente **WebDAV nativo** do BOOX, adicione um servidor com:
   - **URL:** `http://192.168.1.100:8200/`
   - **Usuário / Senha:** os definidos no serviço.
2. Navegue a pasta e abra os PDFs no **leitor nativo** do BOOX.

### Onde os arquivos são baixados?

O leitor de PDF **não faz streaming** — ao abrir, ele baixa uma cópia local e lê essa cópia. Abrindo direto do WebDAV, a cópia costuma ir para um **cache/temporário** do app. Para guardar de forma persistente numa pasta à sua escolha, use o gerenciador de arquivos do BOOX: navegue até o WebDAV → **Copiar** → cole na pasta local desejada.

> Onde salvar é decisão do **cliente** (BOOX), não configuração do servidor WebDAV. O `--read-only` bloqueia apenas escrita no servidor; baixar/ler (GET) continua permitido.

---

## Observações importantes

- **`--read-only` é proposital:** o leitor só lê, sem risco de apagar/alterar a pasta sincronizada. Para permitir que ele gerencie arquivos, remova a flag.
- **É HTTP na LAN:** a senha trafega sem criptografia. Aceitável dentro de casa; para expor à internet, use HTTPS/reverse proxy.
- **WebDAV é sob demanda, não espelho.** Se quiser uma pasta sempre espelhada automaticamente no leitor (offline), isso é papel do **Syncthing rodando também no leitor**, não do WebDAV.
- **Alternativa ao rclone:** `dufs` (binário único em Go) faz o mesmo papel: `dufs "/caminho/da/pasta" -b 0.0.0.0 -p 8200 -a SEU_USUARIO:SUA_SENHA@/:r`.
