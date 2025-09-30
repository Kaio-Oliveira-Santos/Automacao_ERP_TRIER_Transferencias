# Automação de Transferências entre Lojas

Este projeto é um **batch runner em Python com Selenium** para automatizar o processo de transferências entre filiais em um sistema corporativo.  
Com ele, é possível gerar relatórios de sucesso e falha para milhares de itens em poucas horas, reduzindo drasticamente o trabalho manual.

---

## Destaques
- Automação completa da geração de transferências  
- Redução de **2 semanas de trabalho manual para apenas 2 horas**  
- Suporte a planilhas Excel (`.xlsx`) com milhares de produtos  
- Relatórios automáticos de sucesso e falha em `.csv` e `.txt`  
- Captura de **screenshots de erros** para auditoria  

---

## Estrutura de Saída
batch_results/
├── itens_sucesso_.csv # Produtos lançados com sucesso
├── itens_falharam_.csv # Produtos que falharam
├── resumo_*.txt # Resumo por transferência
├── resumo_agregado.txt # Visão consolidada de todas as tasks
└── screenshots/ # Prints automáticos em caso de erro

---

## Pré-requisitos
- Python **3.9+**  
- Google Chrome + ChromeDriver compatível  
- Bibliotecas Python:  

```bash
pip install -r requirements.txt

Arquivo requirements.txt:

selenium
pandas
openpyxl

Como Usar

Clone o repositório

git clone https://github.com/seu-usuario/automacao-transferencias.git
cd automacao-transferencias


Configure suas credenciais e URL em um arquivo .env (não versionado) ou use variáveis de ambiente:

LOGIN_TRIER=seu_usuario
SENHA_TRIER=sua_senha
URL_TRIER=http://SEU_SERVIDOR/


Defina suas tasks no final do script principal (main.py):

tasks = [
    {"loja_origem": "001", "loja_destino": "002", "nome_arquivo": "transferencia_Loja001_Loja002.xlsx"},
    {"loja_origem": "001", "loja_destino": "003", "nome_arquivo": "transferencia_Loja001_Loja003.xlsx"},
]


Execute o batch runner

python main.py


Confira os relatórios em batch_results/.

Exemplo de Saída (resumo_agregado.txt)
======= RESUMO AGREGADO =======
Total tasks: 7
Total itens com sucesso: 4875
Total itens com falha: 125

Detalhe por task:
- arquivo=transferencia_Loja001_Loja002.xlsx 001->002 : success=720 failed=5
- arquivo=transferencia_Loja001_Loja003.xlsx 001->003 : success=698 failed=12
...

Boas Práticas de Segurança

Nunca suba suas credenciais reais no repositório

Utilize .env ou variáveis de ambiente para login e senha

Adicione ao .gitignore:

batch_results/
.env

Roadmap de Melhorias

Paralelização de tasks (executar várias filiais em paralelo)

Dashboard em tempo real para monitorar execução

Containerização com Docker

Autor

Projeto desenvolvido por Kaio Oliveira
.
Inspirado em um desafio real no varejo farmacêutico, onde a automação reduziu semanas de trabalho para apenas algumas horas.
