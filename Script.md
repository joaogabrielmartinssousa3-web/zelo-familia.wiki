# Script Automatizado — Conclusão de Tarefa (Robot Framework)

Este script foi implementado utilizando a arquitetura de palavras-chave (Keywords) e a biblioteca SeleniumLibrary.

```robotframework
* Settings *
Library    SeleniumLibrary

Suite Setup       Dado que o usuário está na tela inicial do Zelo-Família
Suite Teardown    E fecha o navegador da sessão

* Variables *
${URL}               http://127.0.0.1:5500/index.html
${BROWSER}           chrome
${BTN_CONCLUIR}      id=btn-concluir-tarefa

* Test Cases *
CT01 - Deve processar a conclusao de uma tarefa via interface
    Quando o usuário clica no botão de marcar tarefa como concluída
    Então a interface deve exibir um alerta contendo "Tarefa concluída"

* Keywords *
Dado que o usuário está na tela inicial do Zelo-Família
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Quando o usuário clica no botão de marcar tarefa como concluída
    Click Button    ${BTN_CONCLUIR}

Então a interface deve exibir um alerta contendo
    [Arguments]    ${mensagem_esperada}
    ${mensagem_alerta}=    Handle Alert    action=ACCEPT
    Should Be Equal    ${mensagem_alerta}    ${mensagem_esperada}

E fecha o navegador da sessão
    Close Browser