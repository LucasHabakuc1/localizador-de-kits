# Localizador de Kits

Localiza os kits de cada carga e placa a partir do relatório de movimento (FER120), converte as quantidades em caixas e gera o PDF para a separação.

- Busca por NºCarga, placa ou as duas, várias de uma vez (dá para colar colunas do Excel)
- Mostra o endereço de cada kit e quanto separar: caixas, bolsas e unidades avulsas (ex.: 11 UN em caixa de 2 = 5 CX + 1 UN)
- Segue a unidade de cada movimento do FER120 (CX ou PC) e desconta os estornos (EST_EXPED)
- Correção manual por código, salva no navegador
- Resumo por kit, cópia para o Excel e PDF por viagem

## Abrir online

https://lucashabakuc1.github.io/localizador-de-kits/

## Como usar no computador

1. Baixe em **Code → Download ZIP** e extraia.
2. Abra o `index.html` no navegador.
3. Carregue o FER120 (movimento-….txt) e digite a carga ou a placa.

O arquivo é lido no próprio navegador e não é enviado a lugar nenhum. Os dados de exemplo são fictícios, e esta versão pública guarda só os códigos dos kits, sem as descrições do cadastro.
O `.gitignore` bloqueia TXT, PDF e planilhas, para nenhum arquivo da empresa entrar aqui por engano.
