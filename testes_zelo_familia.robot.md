*** Settings ***
Documentation     Testes de Interface (UI) para o projeto Zelo-Família.
...               Focando na validação de relatórios e alertas de emergência.
Library           SeleniumLibrary

*** Variables ***
${BROWSER}        chrome
${URL}            http://localhost:8080/

*** Test Cases ***
Validar Alerta de Emergencia SOS
    [Documentation]    Testa se ao clicar no botão "Acionar SOS", o alerta "SOS ENVIADO!" é exibido.
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    
    # Clicar no botão de SOS
    Click Button    id=btn-sos
    
    # Validar o texto do alerta
    Alert Should Be Present    SOS ENVIADO!
    
    [Teardown]    Close Browser

Validar Geracao de Relatorio
    [Documentation]    Testa se ao clicar no botão "Gerar Relatório", o alerta "Relatório baixado" é exibido.
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    
    # Clicar no botão de Gerar Relatório
    Click Button    id=btn-gerar-relatorio
    
    # Validar o texto do alerta
    Alert Should Be Present    Relatório baixado
    
    [Teardown]    Close Browser
