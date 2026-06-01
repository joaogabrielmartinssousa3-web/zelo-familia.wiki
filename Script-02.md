# Script Automatizado — Barreira de Exclusão (Robot Framework)

```robotframework
* Settings *
Library    SeleniumLibrary

Suite Setup       Dado que o usuário está na tela inicial do Zelo-Família
Suite Teardown    E fecha o navegador da sessão

* Variables *
${URL}               http://127.0.0.1:5500/index.html
${BROWSER}           chrome
${BTN_EXCLUIR}       id=btn-excluir-tarefa

* Test Cases *
CT02 - Deve exibir erro de permissao ao tentar excluir tarefa
    Quando o usuário clica no botão de excluir tarefa
    Então a interface deve exibir um alerta contendo "Erro 403: Sem permissão"

* Keywords *
Dado que o usuário está na tela inicial do Zelo-Família
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Quando o usuário clica no botão de excluir tarefa
    Click Button    ${BTN_EXCLUIR}

Então a interface deve exibir um alerta contendo
    [Arguments]    ${mensagem_esperada}
    ${mensagem_alerta}=    Handle Alert    action=ACCEPT
    Should Be Equal    ${mensagem_alerta}    ${mensagem_esperada}

E fecha o navegador da sessão
    Close Browser