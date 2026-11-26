# 📦 EstoqueMax - Aplicativo de Controle de Inventário

> Aplicativo para celular (PWA) que faz inventário e recebimento de mercadorias lendo o código de barras pela câmera. Registra várias datas de validade para o mesmo produto e exporta os arquivos prontos para o sistema de gestão (ERP/WMS).

[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat&logo=pwa&logoColor=white)](https://web.dev/progressive-web-apps/)
[![IndexedDB](https://img.shields.io/badge/IndexedDB-003B57?style=flat&logo=sqlite&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)

---

## 🌐 Demo ao Vivo

| Portal | Link |
|---|---|
| 📦 EstoqueMax App | [heberthaugusto.github.io/portfolio-app-estoquemax](https://heberthaugusto.github.io/portfolio-app-estoquemax/) |

> ℹ️ Para a experiência completa, acesse pelo **Chrome no Android** e instale via "Instalar app" nos 3 pontinhos. A leitura de código de barras pela câmera requer HTTPS.

---

## 🎯 Sobre o Projeto

O **EstoqueMax** nasceu de uma necessidade real do recebimento e do controle de mercadorias: os aplicativos de inventário disponíveis não permitiam registrar o **mesmo produto com várias datas de validade** em uma única coleta. Ao lançar uma segunda validade, a anterior era substituída.

### Casos de uso

**Recebimento de mercadoria.** O operador escaneia cada produto com a câmera e informa a quantidade recebida e a validade da embalagem. Se o mesmo produto chega em lotes com datas diferentes (comum em alimentos e produtos de higiene), cada validade é registrada separadamente. Ao final, o app exporta os arquivos prontos para importação no sistema de gestão.

**Controle de validades.** O arquivo `_validade.txt` traz uma linha por lote e alimenta planilhas ou sistemas de controle de vencimento. Com ele dá para saber quais unidades vencem em cada data e planejar o giro do estoque.

**Inventário periódico.** O operador percorre as prateleiras escaneando os produtos. O app identifica cada item pelo catálogo importado, registra a quantidade e gera dois arquivos: um detalhado por validade e outro no formato de coletor, para importação no ERP.

---

## ✨ Funcionalidades Implementadas

O número ao lado de alguns itens leva a uma nota, no fim da página, com o detalhe técnico.

### 📷 Coleta de Estoque
- Leitura automática de código de barras pela câmera traseira (EAN-13, EAN-8, Code 128)
- Identificação instantânea do produto pelo catálogo importado
- **Reconhece o código dos produtos fracionados**, que traz o SKU embutido, sem precisar digitar[^fracionado]
- Inserção manual com busca por **SKU ou nome**, priorizando o SKU exato
- **Múltiplas validades** por produto: cada validade gera uma linha separada no arquivo exportado
- Data de validade **opcional**, para produtos sem validade
- 💡 **Lanterna integrada**: botão na tela da câmera para acender e apagar a lanterna do celular, que desliga sozinha ao fechar a câmera
- Edição e exclusão de lançamentos depois do registro
- Card com **totais em tempo real**: produtos distintos e total de unidades contadas
- Botão flutuante de acesso rápido ao scanner

### 📂 Catálogo de Produtos
- Importação por arquivo `.txt` com separador `|`, testada com **mais de 63.000 produtos**
- Importação em lotes com barra de progresso, sem travar a tela[^lotes]
- **Importação incremental**: produtos já cadastrados são ignorados
- Cadastro manual com código de barras, nome, SKU, categoria e unidade
- Busca em tempo real por nome, código de barras ou SKU[^indices]

### 📄 Exportação
Ao exportar, **dois arquivos `.txt` são gerados ao mesmo tempo**.

**`NOME_validade.txt`** traz o detalhamento completo, com uma linha por lote de validade:

| Coluna | Conteúdo | Exemplo |
|---|---|---|
| 1 | SKU | `572` |
| 2 | Código de barras | `7896051115090` |
| 3 | Nome do produto | `LEITE CONDENSADO ITAMBE 1KG` |
| 4 | Data de validade (DD-MM-AA) | `09-01-27` |
| 5 | Quantidade | `48` |

```
572|7896051115090|LEITE CONDENSADO ITAMBE 1KG|09-01-27|48
572|7896051115090|LEITE CONDENSADO ITAMBE 1KG|04-04-27|60
```

**`NOME.txt`** segue o formato de coletor para importação no ERP, com a quantidade total por produto:

| Coluna | Conteúdo | Regra de formatação |
|---|---|---|
| 1 | Código de barras | 14 caracteres, com espaços à direita se for menor |
| 2 | Quantidade total | 5 dígitos, com zeros à esquerda. Soma todas as validades do produto |

```
7896051115090 ;00108
```

Os arquivos podem ser enviados ao **Google Drive** com um toque, pelo compartilhamento nativo do Android (Web Share API).

### 🕐 Histórico de Contagens
- Registro automático das últimas **20 coletas exportadas**, com nome, data e hora e quantidade de lançamentos
- Recarregamento de qualquer coleta anterior na tela de trabalho
- Confirmação obrigatória antes de substituir uma contagem em andamento, para evitar perda acidental de dados

---

## 🏗️ Arquitetura e Decisões Técnicas

| Decisão | Por quê |
|---|---|
| **PWA sem framework, em um único arquivo** | Instala como aplicativo direto do navegador, sem loja de aplicativos, e é publicado pelo GitHub Pages. |
| **Catálogo no IndexedDB** | Um catálogo com mais de 60 mil produtos não cabe no armazenamento simples do navegador.[^indexeddb] |
| **Contagem em andamento no localStorage** | São poucos registros, atualizados a todo momento. O armazenamento simples é mais direto para isso. |
| **Busca por índices** | Encontra o produto na hora, qualquer que seja o tamanho do catálogo.[^indices] |
| **Importação em lotes** | Carrega o catálogo sem travar a tela e mostra o progresso.[^lotes] |
| **Detecção de códigos fracionados** | Identifica o produto fracionado pelo código impresso, sem precisar recadastrar.[^fracionado] |
| **html5-qrcode** | Biblioteca madura para ler códigos pela câmera no navegador, com os principais formatos usados no varejo. |
| **Web Share API** | Envia os arquivos gerados direto para o Google Drive, com menos toques para o usuário. |
| **Service Worker** | O app funciona sem internet depois de instalado e se atualiza sozinho, sem reinstalar. |

---

## 🛠️ Stack Tecnológica

```
Frontend:         HTML5 · CSS3 · JavaScript (ES2022)
Armazenamento:    IndexedDB · localStorage
Scanner:          html5-qrcode (CDN)
Tipografia:       Space Grotesk · JetBrains Mono (Google Fonts)
Hospedagem:       GitHub Pages (HTTPS automático)
PWA:              Web App Manifest · Service Worker
Compartilhamento: Web Share API
```

---

## 📱 Como Instalar no Android

1. Acesse o link pelo **Chrome**
2. Toque nos **3 pontinhos** → **"Instalar app"**
3. O app é adicionado à tela inicial e abre em tela cheia, sem barra do navegador
4. Na primeira abertura, permita o acesso à câmera

> Funciona offline após a instalação. Atualizações são aplicadas automaticamente na próxima abertura com internet.

---

## 📁 Estrutura do Projeto

```
portfolio-app-estoquemax/
├── index.html       Aplicativo completo (single-file PWA)
├── manifest.json    Configuração PWA (nome, ícone, start_url)
├── sw.js            Service Worker (cache offline)
├── icon-192.png     Ícone para tela inicial (192×192 px)
├── icon-512.png     Ícone para splash screen (512×512 px)
└── README.md        Este arquivo
```

---
> ⚖️ **Uso do código:** Este repositório é disponibilizado apenas para fins de portfólio e avaliação profissional. Todos os direitos reservados. Não é permitido copiar, modificar, distribuir ou usar o código, no todo ou em parte, para qualquer finalidade, sem autorização por escrito.
---

## 👤 Autor

Desenvolvido por **Heberth Augusto**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/heberth-augusto-ti/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=flat&logo=github&logoColor=white)](https://github.com/heberthaugusto)

---

*Projeto desenvolvido utilizando a **Claude IA** como assistente de desenvolvimento.*

---

## 📝 Notas

[^fracionado]: **Códigos fracionados.** São códigos de 13 dígitos que começam com 2 e seguem o padrão `2[SKU]0000XX`, com o SKU embutido. Quando o código lido não está no catálogo e segue esse padrão, o app extrai o trecho do SKU e procura o produto por ele. O formato é conferido por mais de um critério (tamanho, primeiro dígito e posição dos zeros), para evitar falsos positivos.

[^lotes]: **Importação em lotes.** Processar 60 mil registros de uma vez travaria a tela. O catálogo é gravado em lotes de 2.000 registros, com uma pausa entre eles (`await new Promise(r => setTimeout(r, 0))`) que devolve o controle ao navegador. Assim a tela continua respondendo e a barra de progresso é atualizada.

[^indices]: **Índices do IndexedDB.** O catálogo tem índices por `barcode`, `sku` e `name`. Sem eles, cada busca percorreria os registros um a um (cursor scan). Com eles a busca é O(log n), praticamente instantânea com 60 mil produtos.

[^indexeddb]: **IndexedDB x localStorage.** O localStorage tem limite de cerca de 5 MB, e o catálogo ocupa cerca de 9,5 MB. O IndexedDB suporta centenas de MB.
