# ValidaJá!: Entendendo o Funcionamento

Bem-vindo ao ValidaJá! Esta ferramenta foi projetada para ajudar a identificar boletos bancários que podem ser fraudulentos, utilizando Inteligência Artificial para comparar um boleto novo com referências previamente cadastradas.

**✨ Para Testes Rápidos:**
O projeto inclui uma pasta chamada `samples/` (ou um local similar) com três boletos de exemplo criados especificamente para demonstração e **não possuem validade real ou utilidade para pagamentos**:
* `bem-estar-jul.pdf` (Boleto original de exemplo)
* `bem-estar-ago.pdf` (Outro boleto original de exemplo da mesma conta)
* `bem-estar-fake.pdf` (Boleto falso de exemplo, para testar a detecção)

Você pode usar os arquivos `bem-estar-jul.pdf` e `bem-estar-ago.pdf` para cadastrar uma conta de referência e, em seguida, usar o `bem-estar-fake.pdf` para testar a funcionalidade de detecção de fraude.

## Passo 1: Cadastrando uma Conta de Referência

Para que o ValidaJá! possa analisar seus boletos, ele precisa aprender com exemplos verdadeiros.


1.  **Acesse "Cadastrar Conta de Referência"**: No sistema, encontre a seção para adicionar novas contas.
2.  **Dê um Nome e Adicione Boletos Originais**:
    * Dê um apelido para a conta (ex: "Plano de Saúde Teste", usando os arquivos da pasta `samples/`).
    * Faça o upload de pelo menos 2 (dois) boletos **ORIGINAIS** e **LEGÍTIMOS** dessa mesma conta. É ideal que sejam de meses diferentes. (Ex: use `bem-estar-jul.pdf` e `bem-estar-ago.pdf`).
    * *Interface de cadastro de referência:*
        ![](https://github.com/diogolast/validaja/blob/main/samples/2.png)
3.  **Processe e Salve**: Após adicionar os arquivos, clique para processar. O sistema irá extrair os dados e salvar esta conta como uma referência para futuras comparações.
    * *Exemplo de conta cadastrada:*
        ![](https://github.com/diogolast/validaja/blob/main/samples/3.png)

## Passo 2: Verificando um Novo Boleto

Com a conta de referência salva, você já pode verificar boletos suspeitos.

1.  **Acesse "Verificar Novo Boleto"**: Vá para a seção de verificação.
2.  **Selecione a Conta e Faça Upload do Boleto**:
    * Escolha a conta de referência que você cadastrou (ex: "Plano de Saúde Teste").
    * Faça o upload do arquivo PDF do boleto que você quer analisar (Ex: use `bem-estar-fake.pdf` da pasta `samples/`).
    * *Exemplo de seleção de arquivo:*
        *(Imagem: Link para `1.png` - Tela genérica de seleção de arquivos PDF)*
3.  **Análise dos Dados**: O sistema irá extrair as informações do boleto enviado.
    * *Exemplo dos dados extraídos pelo sistema:*
        ![](https://github.com/diogolast/validaja/blob/main/samples/4.png)
4.  **Veja o Resultado da Análise**: Após o processamento, o ValidaJá! mostrará se o boleto parece legítimo ou potencialmente fraudulento.

## Entendendo o Resultado da Análise

O sistema fornecerá uma avaliação e um nível de confiança:

* **BOLETO PARECE LEGÍTIMO**:
    * Cor verde. Indica que o boleto confere com os dados de referência e as variações são normais (como data ou valor, dentro do esperado).
    * Recomendação: PAGAR.
    * **Nível de Confiança**: Ex: 90.0%.
    * **Diferenças Encontradas**: Lista variações normais.
    * *Exemplo de resultado legítimo:*
        ![](https://github.com/diogolast/validaja/blob/main/samples/6.png)

* **BOLETO POTENCIALMENTE FRAUDULENTO**:
    * Cor vermelha. Alerta para divergências críticas que sugerem fraude.
    * Recomendação: NÃO PAGAR.
    * **Nível de Confiança**: Ex: 95.0%.
    * **Diferenças Encontradas e Pontos Suspeitos**: Destaca os problemas, como "Agência/cedente diferente".
    * *Exemplo de resultado fraudulento (você deve ver algo assim ao testar o `bem-estar-fake.pdf`):*
        ![](https://github.com/diogolast/validaja/blob/main/samples/5.png)

---

**⚠️ Lembre-se Sempre!**

O ValidaJá! é uma ferramenta de auxílio poderosa, mas a verificação final é sua.
* **Analise os dados com atenção**: Mesmo com um resultado "LEGÍTIMO", confira os dados do beneficiário e os valores.
* **Em caso de "POTENCIALMENTE FRAUDULENTO" ou qualquer dúvida**: NÃO PAGUE. Contate diretamente a empresa ou pessoa que deveria receber o pagamento através de um canal oficial e confiável para confirmar a autenticidade do boleto.

Para informações sobre instalação e configuração, consulte o [README principal do projeto](https://github.com/diogolast/validaja).