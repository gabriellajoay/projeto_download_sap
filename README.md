# projeto_download_sap

Automação SAP – Extração de Ordens de Produção
Este projeto automatiza a extração de Ordens de Produção no SAP utilizando Python e SAP GUI Scripting, eliminando etapas manuais e garantindo maior agilidade e padronização no processo.

Funcionalidades
Conexão automática ao SAP (com tentativa de reaproveitar sessão já aberta ou iniciar nova)
Identificação dinâmica do ambiente SAP via arquivo externo (caminho_sap.txt)
Acesso direto à transação (XYZ)
Seleção automática de variante (/ORDEM PLANEJADA)
Execução da consulta
Exportação do relatório em formato .xls
Salvamento em diretório de rede com nome dinâmico (data e hora)
Registro de início e fim da execução no terminal
Encerramento automático da sessão SAP

Tecnologias utilizadas
Python
win32com.client (SAP GUI Scripting)
subprocess e os (automatização de processos)
datetime (controle de tempo e nomenclatura de arquivos)

Estrutura e Pré-requisitos
SAP GUI instalado com Scripting habilitado
Arquivo caminho_sap.txt no Desktop do usuário com o nome da conexão SAP
Permissão de acesso ao diretório de rede:
//caminhorede/corporativo/Ordens de Produção

Como funciona
O script:
Identifica o usuário logado no Windows
Lê o ambiente SAP a partir de um arquivo local
Conecta ao SAP (ou abre caso não esteja em execução)
Executa a transação e aplica uma variante específica
Exporta os dados automaticamente
Salva o arquivo com timestamp
Finaliza a sessão

Benefícios
Redução de esforço manual
Padronização da extração
Diminuição de erros operacionais
Pronto para integração com pipelines de dados ou relatórios
