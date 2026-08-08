# clipHarbor

Gerenciador de área de transferência para **Windows 11 x64**. Guarda um
histórico pesquisável de tudo que você copia, cola qualquer entrada anterior de
volta no aplicativo em que você estava, e armazena trechos reutilizáveis — tudo
na sua máquina, sem conta, sem servidor e sem sincronização.

Este repositório contém **apenas os binários publicados**. O código-fonte não
fica aqui.

**[→ Baixar a versão mais recente](../../releases/latest)**

---

## Instalação

Não há instalador. clipHarbor é um executável único.

1. Baixe o `.zip` da [última release](../../releases/latest).
2. Extraia em qualquer pasta — por exemplo `C:\Programas\clipHarbor`.
3. Execute `clipharbor.exe`.

Não é necessário instalar o Visual C++ Redistributable nem nenhuma outra
dependência: o executável é autocontido.

Na primeira execução o clipHarbor cria seu diretório de dados, registra os
atalhos globais e adiciona um ícone na bandeja do sistema.

### O aviso do Windows

O executável **não é assinado digitalmente**. Ao abrir pela primeira vez, o
Windows mostra "O Windows protegeu o seu computador" e identifica o editor como
desconhecido.

Para executar: clique em **Mais informações** → **Executar assim mesmo**.

### Conferindo o download

Como não há assinatura, cada release traz um arquivo `.sha256`. Para verificar
que o arquivo baixado é exatamente o que foi publicado:

```powershell
Get-FileHash .\clipharbor-*-windows-x64.zip -Algorithm SHA256
```

Compare o resultado com o conteúdo do `.sha256`. Se não bater, não execute.

---

## Como usar

### Abrindo

| Ação | Atalho |
|---|---|
| Abrir o histórico | `Ctrl`+`Shift`+`V` |
| Abrir os trechos | `Ctrl`+`Shift`+`B` |

Ambos também estão no menu da bandeja. Com licença Pro, os dois podem ser
reconfigurados.

### No histórico

A caixa de busca já vem com o foco: comece a digitar para filtrar.

| Ação | Tecla |
|---|---|
| Navegar pelos resultados | `↑` / `↓` |
| Colar a entrada com todos os formatos | `Enter` |
| Copiar sem colar | `Ctrl`+`Enter` |
| Colar como texto simples | `Shift`+`Enter` |
| Fixar / desafixar | `Ctrl`+`P` |
| Salvar como trecho | `Ctrl`+`S` |
| Excluir a entrada | `Delete` |
| Colar uma das nove primeiras entradas (Pro) | `Alt`+`1` … `Alt`+`9` |
| Abrir os trechos | `Ctrl`+`B` |
| Fechar | `Esc` |

Ao colar, a janela fecha, o foco volta para o aplicativo que estava ativo antes
e o texto é colado lá. Se você desligar **Colar automaticamente** nas
configurações, a entrada apenas vai para a área de transferência e você cola
manualmente.

### Nos trechos

| Ação | Tecla |
|---|---|
| Novo trecho | `Ctrl`+`N` |
| Salvar o trecho em edição | `Ctrl`+`S` |
| Colar o trecho selecionado | `Enter` |
| Copiar sem colar | `Ctrl`+`Enter` |
| Navegar pela lista | `↑` / `↓` |
| Navegar entre pastas | `Alt`+`←` / `Alt`+`→` |
| Reordenar o trecho | `Alt`+`↑` / `Alt`+`↓` |
| Excluir (pressione duas vezes para confirmar) | `Delete` |
| Fechar | `Esc` |

### Na bandeja

Abrir histórico, abrir trechos, pausar ou retomar a captura, limpar o
histórico, configurações, sobre e sair.

**Pausar a captura** é o jeito rápido de manter algo sensível fora do
histórico sem mexer em configuração nenhuma.

---

## Configurações

| Configuração | Padrão | Observação |
|---|---|---|
| Atalho do histórico | `Ctrl`+`Shift`+`V` | Só no Pro |
| Atalho dos trechos | `Ctrl`+`Shift`+`B` | Só no Pro; precisa ser diferente do outro |
| Máximo de itens | 500 | 10–100.000; no gratuito o limite é 5 |
| Tamanho máximo por item | 10 MB | 1 KB–100 MB; imagens têm limite adicional de 5 MB |
| Excluir itens após N dias | Desligado | 1–3.650 dias; só no Pro |
| Iniciar com o Windows | Desligado | |
| Colar automaticamente | Ligado | Desligado = só copia, não cola |
| Manter fixados ao limpar | Ligado | |
| Limpar histórico ao sair | Desligado | |
| Pausar captura | Desligado | Também na bandeja |
| Aplicativos ignorados | Vazio | Um executável por linha, ex. `KeePassXC.exe` |
| Tema | Seguir o sistema | Claro / escuro / sistema |
| Idioma | Inglês | Oito idiomas, ou seguir o sistema; só no Pro |

A **lista de ignorados** é o que impede que algo copiado de um gerenciador de
senhas chegue ao histórico. Vale configurar antes de usar para valer.

---

## Gratuito e Pro

clipHarbor é vendido como **licença perpétua**: um pagamento, sem validade,
verificada offline. A versão gratuita é um histórico completo e funciona para
sempre — não é um período de teste.

| | Gratuito | Pro |
|---|---|---|
| Entradas no histórico | 5 | Ilimitado (500 por padrão, ajustável de 10 a 100.000) |
| Formatos capturados | Texto e links | Texto, links, HTML, RTF, imagens, listas de arquivos |
| Entradas fixadas | 3 | Ilimitado |
| Buscar, colar, colar sem formatação, só copiar | Sim | Sim |
| Trechos | Não | Ilimitados, com pastas aninhadas |
| Atalhos globais | Fixos | Reconfiguráveis |
| `Alt`+`1`–`9` | Não | Sim |
| Excluir por idade | Não | Sim |
| Idioma da interface | Inglês | Selecionável, ou seguir o sistema |
| Bandeja, temas, pausar, ignorados, limpar ao sair, iniciar com Windows | Sim | Sim |

Para ativar, cole o token da licença no campo da janela de configurações e
confirme. Nenhuma conexão de rede é feita.

Duas regras protegem quem já pagou: um recurso já publicado nunca passa para um
nível pago superior depois, e o nível de uma licença nunca é rebaixado. Licença
ausente, corrompida ou ilegível cai para o gratuito em vez de travar o
aplicativo, e rebaixar nunca apaga dados — os trechos existentes continuam
legíveis e coláveis, apenas não podem ser editados ou criados sem licença.

---

## Onde ficam os seus dados

Tudo em `%LOCALAPPDATA%\clipHarbor`:

- o banco SQLite do histórico;
- os conteúdos grandes, gravados como blobs;
- `settings.json`;
- `license.txt`, quando há licença ativada.

Os conteúdos copiados são protegidos com **DPAPI**, o que os amarra à sua conta
de usuário do Windows — outra conta na mesma máquina não consegue lê-los.

## Privacidade

Nenhum conteúdo da área de transferência sai do computador. Não há conta, nem
servidor, nem sincronização, nem telemetria, nem envio automático de relatório
de erro. A verificação da licença também é offline.

## Desinstalando

Não há entrada em "Adicionar ou remover programas", porque não há instalador.

1. Se você ativou **Iniciar com o Windows**, desligue essa opção nas
   configurações antes de remover o executável.
2. Feche o clipHarbor pela bandeja.
3. Apague a pasta onde você extraiu o `clipharbor.exe`.
4. Para apagar também o histórico e as configurações, apague
   `%LOCALAPPDATA%\clipHarbor`.
