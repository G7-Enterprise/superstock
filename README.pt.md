# SuperStock — Beta pública

> ⚠️ **ESTA É UMA VERSÃO DE TESTE (BETA)**
> SuperStock está em fase beta. Pode conter erros. **Se você encontrar uma falha, reporte-a** — seu relato nos ajuda a corrigi-la antes do lançamento comercial.

[![License: Propietario](https://img.shields.io/badge/Licencia-Propietario-red)](LICENSE)

---


<p align="center">
<img src="assets/portada-windows.png" alt="SuperStock — Punto de venta e inventario para Windows" width="720">
</p>

▶️ **[Assistir ao vídeo de apresentação](https://g7-enterprise.github.io/superstock/assets/video-superstock.mp4)** — SuperStock em ação

## 🌐 Idiomas

- **Español** — este archivo
- [English](README.en.md) · [Italiano](README.it.md) · [Français](README.fr.md) · **Português — este arquivo** · [Deutsch](README.de.md)

O **instalador** inclui também **português (Brasil)** — 7 idiomas no total.

---

## O que é SuperStock?

SuperStock é um sistema de ponto de venda e inventário para Windows com:

- 💰 **Caixa e vendas** — tickets, pagamentos mistos, crédito, devoluções, fechamentos de turno
- 📦 **Inventário por lotes** — entradas, saídas, estoque mínimo, perdas, reservas com sinal
- 👥 **Clientes e crédito** — carteira, agenda, histórico de compras
- 📱 **App móvel Android** — catálogo, pedidos pelo telefone, fila de cobranças na Master
- 🌐 **Rede Master/Escravo** — uma loja central e várias caixas autônomas que sincronizam
- 🧾 **Catálogo web HTML/PDF** — para publicar sua loja online
- 🧑‍💼 **RH** — funcionários, ponto, horários, férias, avaliações, folha de pagamento
- 🌍 **Interface em 6 idiomas** + **manual interativo** com voz em 6 idiomas
- 🔒 **Licenças por equipamento** com teste gratuito de 30 dias

---

## 📥 Requisitos

| Componente | Requisito |
|---|---|
| Sistema | Windows 10/11 (64 bits) |
| Banco de dados | [XAMPP](https://www.apachefriends.org/) com **MySQL** (porta 3306) — [download oficial](https://www.apachefriends.org/download.html) |
| Rede (opcional) | Para o modo Master/Escravo: rede local entre equipamentos |
| Móvel (opcional) | Android 8+ para o app SuperStock Mobile |

> **Não inclua o XAMPP no teste se você já tem MySQL/MariaDB** — você só precisa do serviço rodando na porta 3306.


📖 **[Manual interativo online](https://g7-enterprise.github.io/superstock/manual/)** — disponível em 6 idiomas com leitura de voz.

⬇️ **[Baixar XAMPP](https://www.apachefriends.org/download.html)** — escolha o instalador para Windows.

---

## 🚀 Instalação (resumo)

1. Instale o **XAMPP** e inicie o **MySQL** pelo painel de controle.
2. Execute `SuperStock_Network_Setup_vX.X.X.exe` → escolha o idioma → **Master** (loja única) ou **Slave** (caixa autônoma que se conecta a uma Master).
3. Na primeira inicialização, o assistente pedirá os **dados da empresa** (o `tenant_id` é gerado automaticamente), o **CNPJ** e o **usuário administrador**.
4. O programa cria o banco de dados automaticamente.

> O **tenant_id** identifica sua empresa na nuvem. Não o compartilhe nem o altere manualmente.

📖 **Manual completo**: é instalado junto com o programa (`MANUAL_SUPERSTOCK_INTERACTIVO_*.html`) e também está disponível no menu de ajuda, com seletor de idioma e leitura em voz alta.

---

## 📱 App móvel

<p align="center">
<img src="assets/portada-android.png" alt="SuperStock Mobile para Android" width="360">
</p>


`SuperStock_Mobile.apk` — catálogo, pedidos e cobranças pelo Android. Requer vinculação com a Master (QR a partir de **Vincular dispositivo Android** em Configurações).

---

## 🐛 Como reportar erros (importante!)

Abra uma **Issue** neste repo com:

- [ ] **Versão** do programa (aparece no título da janela / `version.json`)
- [ ] **O que você estava fazendo** (ex: "cancelar venda", "mudar idioma para alemão")
- [ ] **O que aconteceu** (texto exato do erro ou comportamento estranho)
- [ ] **Captura de tela** se aplicável
- [ ] **Logs**: procure na pasta de instalação (`logs/` ou ao lado do exe) e anexe o mais recente

Modelo rápido:

```
Versão: 4.6.xxx
Passos: 1) ... 2) ...
Resultado esperado: ...
Resultado atual: ...
```

---

## ⚖️ Aviso legal — BETA

- Esta é uma **versão de teste** sem garantia. Use **dados de teste**, não dados reais de clientes.
- O programa é protegido por licença: cada PC se identifica por hardware e tem **30 dias de teste**.
- Não redistribua o instalador como seu nem remova os avisos de licença.
- Os erros encontrados durante a beta serão corrigidos antes do lançamento comercial.

© 2026 G7 Enterprise — Todos os direitos reservados.
