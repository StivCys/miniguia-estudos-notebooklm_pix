# Engenharia de Prompts

# prompt 1 - gerar o mapa mental da integração da api do Bradesco

gere o mapa mental com o passo a passo para a integração PIX usando a api do Bradesco

### Resultado

imagem gerada : artefatos_gerados/NotebookLM_Mind_Map_Bradesco.png

---

## Prompt 2

Explique o fluxo completo de uma cobrança PIX dinâmica usando a API do Bradesco.

### Resultado

Foi possível compreender a sequência:

ERP → API Bradesco → SPI → Banco Pagador → Confirmação.

"1. Autenticação e Autorização (mTLS e OAuth 2.0)
Antes de interagir com as funcionalidades de cobrança, o sistema do recebedor deve se autenticar de forma segura:
Conexão mTLS: É obrigatório o uso de um certificado digital (ICP-Brasil ou emitido por autoridade certificadora reconhecida) para estabelecer uma conexão TLS mútua com os servidores do Bradesco
.
Obtenção do Token: O sistema realiza uma requisição POST para o endpoint de token (/oauth/token), utilizando o Client Credentials Flow com seu client_id e client_secret
.
Token JWT: Como resposta, o Bradesco retorna um Access Token (JWT) que deve ser incluído no cabeçalho Authorization de todas as chamadas subsequentes aos endpoints da API Pix
. 2. Criação da Cobrança Imediata (Dynamic QR Code)
Com o token ativo, o recebedor cria a cobrança definindo os parâmetros necessários:
Endpoint: Utiliza-se o método PUT /cob/{txid} para criar uma cobrança com um identificador de transação específico, ou POST /cob para que o próprio PSP gere o txid
.
Campos Obrigatórios: Devem ser informados a chave Pix do recebedor, o valor da transação (campo valor.original) e os dados do devedor (opcional para cobranças imediatas)
.
txid Único: O txid deve ser único para aquele CPF/CNPJ do recebedor, garantindo a conciliação futura e evitando duplicidade (idempotência)
. 3. Geração e Apresentação do QR Code
Diferente do QR Code estático, o dinâmico é configurado com uma URL (chamada de location):
Location: Na resposta da criação da cobrança, a API retorna uma URL de localização que aponta para o payload JSON daquela transação específica
.
Payload JSON: Este arquivo contém os detalhes completos da transação e é o que o aplicativo do pagador acessará ao ler o código
.
Renderização: O Bradesco oferece endpoints como o PUT /cob-emv/{txid}, que já retornam a string do Pix Copia e Cola (EMV) e a imagem do QR Code em base64 pronta para exibição ao cliente
. 4. Processo de Pagamento (Visão do Pagador)
Leitura: O usuário pagador lê o QR Code com o aplicativo de seu banco.
Resolução da URL: O aplicativo do pagador extrai a location, valida a segurança do domínio e recupera o payload JSON com os dados do recebedor e o valor
.
Confirmação: O pagador confere os dados e autoriza a transação. O pagamento é liquidado instantaneamente pelo Sistema de Pagamentos Instantâneos (SPI)
. 5. Confirmação do Recebimento e Conciliação
O recebedor pode confirmar o sucesso do pagamento de duas formas:
Polling (Consulta Ativa): O sistema do recebedor chama o endpoint GET /cob/{txid}. Se o campo status retornar como "CONCLUIDA", o crédito foi realizado
.
Webhook (Notificação Passiva): Caso o recebedor tenha configurado uma URL de notificação (PUT /webhook/{chave}), o Bradesco envia automaticamente um aviso (callback) assim que o Pix associado àquele txid é creditado na conta
.
Após a confirmação, o recebedor pode liberar o produto ou serviço, completando o ciclo
"

---

## Prompt 2

Crie um glossário contendo todas as siglas encontradas na documentação.

### Resultado

Foi gerado um relatório contendo as siglas mais relevantes (artefatos_gerados/glossario.csv).

### Observações

Foi necessário refinar o prompt para obter um resultado mais completo.

---
