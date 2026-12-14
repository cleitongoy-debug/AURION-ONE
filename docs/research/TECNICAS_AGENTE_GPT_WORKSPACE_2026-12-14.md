# Técnicas do GPT Workspace para outros agentes de IA

**Data de transcrição/consolidação:** 14/12/2026  
**Origem:** arquivo recebido `tecnicas-agente-gptworkspace.txt`.  
**Classificação:** referência de terceiro; recursos e disponibilidade não foram verificados nesta consolidação.

## 1. O que o material chama de GPT Workspace

O texto-fonte descreve o GPT Workspace como assistente de IA independente para Google Workspace, sem afiliação à OpenAI ou ao Google, capaz de interpretar pedidos em linguagem natural e atuar em Gmail, Drive, Docs, Sheets, Slides, Forms, Calendar, Meet, Tasks e Contacts, dentro das permissões concedidas.

## 2. Locais de disponibilidade citados pela fonte

- Web app: https://gpt.space/app
- Extensão do Chrome.
- Add-ons para Google Docs, Sheets, Slides, Forms, Gmail, Drive e Meet.
- Google Chat.
- Fórmulas GPT no Google Sheets.
- Conectores com Claude e ChatGPT.

A lista acima é uma transcrição do material recebido, não uma confirmação de disponibilidade atual, compatibilidade, segurança ou vínculo oficial.

## 3. Fórmulas citadas no material

O texto-fonte apresenta os nomes e exemplos abaixo, usando ponto e vírgula como separador no padrão brasileiro:

| Fórmula | Uso descrito na fonte | Exemplo citado |
|---|---|---|
| `=GPT` | Gerar resposta a partir de comando. | `=GPT("resuma este texto"; A2)` |
| `=GPT_LIST` | Retornar lista, um item por célula. | `=GPT_LIST("liste 5 ideias de nomes para uma cafeteria"; A1)` |
| `=GPT_TABLE` | Gerar tabela com cabeçalhos. | `=GPT_TABLE("tabela com 3 produtos e seus preços estimados")` |
| `=GPT_WEB` | Buscar informação na web. | `=GPT_WEB("preço atual do dólar em reais")` |
| `=GPT_TRANSLATE` | Traduzir texto. | `=GPT_TRANSLATE(A2; "português"; "inglês")` |
| `=GPT_FILE` | Ler/extrair informação de arquivo. | `=GPT_FILE("https://drive.google.com/file/d/ID_DO_ARQUIVO"; "resuma o conteúdo")` |
| `=GPT_IMAGE` | Gerar imagem a partir de descrição. | `=GPT_IMAGE("logo minimalista de um café")` |
| `=GPT_COMPLETE` | Completar texto iniciado. | `=GPT_COMPLETE("As principais tendências de IA em 2026 são")` |
| `=GPT_CLASSIFY` | Classificar texto em categorias. | `=GPT_CLASSIFY(A2; "positivo, negativo, neutro")` |

**Validação obrigatória antes de uso:** confirmar se a fórmula existe na versão atual, nome exato, sintaxe, separador regional, escopo de dados, permissões, política de retenção, custo, limite e comportamento de erro. Não executar fórmulas em planilha de produção sem testar primeiro em cópia controlada.

## 4. Boas práticas de delegação descritas

- Delegar ao especialista adequado ao tipo de arquivo: Sheets para planilhas, Docs para documentos, Slides para apresentações e Gmail para e-mails.
- Fornecer contexto suficiente: nomes, datas, números, formato e resultado esperado.
- Identificar destino exato: arquivo, aba, intervalo, pasta ou mensagem.
- Usar automações para tarefas repetitivas, quando a plataforma oferecer o gatilho e a permissão necessários.

O texto cita gatilhos de novos e-mails, alterações em planilhas, novos arquivos em pasta do Drive, respostas de formulários, eventos de calendário e término de reuniões do Meet com transcrição. Cada gatilho deve ser validado individualmente no produto e na conta efetivamente conectados.

## 5. Limites atribuídos pelo texto-fonte

- Não acessaria o disco local C: nem OneDrive, Dropbox ou iCloud; trabalharia com Google Drive.
- Páginas web seriam somente leitura.
- Planos, preços e limites estariam em https://gpt.space/app/pricing.

Esses limites são declarações do documento recebido e podem mudar. Conferir documentação e interface atuais antes de orientar uma implantação.

## 6. Protocolo de avaliação para agentes AURION

Antes de incorporar qualquer função ao AURION, registrar:

1. **IDENTIFICAÇÃO:** produto, fornecedor, versão, URL oficial e data da consulta.
2. **CAPACIDADE:** ação exata que o recurso executa; leitura, escrita, edição ou envio.
3. **PERMISSÃO:** conta conectada, escopo autorizado e confirmação de acesso.
4. **TESTE:** entrada controlada, saída observada, erros e repetibilidade.
5. **SEGURANÇA:** dados acessados, armazenamento, compartilhamento, retenção e tratamento de segredos.
6. **CUSTO/LIMITE:** plano, cotas, frequência, tamanho máximo e comportamento ao exceder.
7. **STATUS:** `CANDIDATO`, `VALIDADO`, `EXPERIMENTAL` ou `REJEITADO`, com evidência e data.

**Regra:** recurso citado não é recurso validado. Só classificar como VALIDADO após teste observável na conta e versão que serão utilizadas.

## 7. Referência e integridade

O arquivo de texto original recebido foi preservado sem alterações em `tecnicas-agente-gptworkspace.txt`, ao lado desta versão normalizada. Esta versão corrige acentuação e organização, sem transformar alegações de terceiros em garantias de funcionamento.

**Status:** transcrição organizada; verificação externa de produto, fórmulas, preços e disponibilidade não realizada.
