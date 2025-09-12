// ==UserScript==
// @name        Script 4 processos - Correção Nacionalidade
// @namespace   http://tampermonkey.net/
// @version     1.20
// @description Preenche formulários automaticamente com 4 perfis diferentes, corrigindo a seleção de nacionalidade, gênero e removendo acentos dos nomes.
// @author      João Filipe
// @match       https://visa.vfsglobal.com/*
// @grant       none
// ==/UserScript==

(function () {
    'use strict';

    // Perfis de preenchimento
    const perfis = [
        {
            nome: "HENRIQUE ALBANO",
            primeiroNome: "HENRIQUE ALBANO MENEZES",
            ultimoNome: "ANTONIO",
            dataNascimento: "24/02/1995",
            numeroPassaporte: "N3340631",
            dataExpiracaoPassaporte: "01/07/2034",
            telefone: "942603743",
            email: "23JUMAR@TOHRU.ORG",
            codigoPais: "244",
            genero: "Male", // Masculino
            nacionalidade: "Angola"
        },
        {
            nome: "NACIONAL NIKUNA",
            primeiroNome: "NIKUNA NZAU",
            ultimoNome: "FERNANDES",
            dataNascimento: "12/01/1995",
            numeroPassaporte: "N2753078",
            dataExpiracaoPassaporte: "16/06/2032",
            telefone: "947771912",
            email: "23JUMAR@TOHRU.ORG",
            codigoPais: "244",
            genero: "Male", // Masculino
            nacionalidade: "Angola"
        },
{
            nome: "SCHENGUEM MARIA",
            primeiroNome: "MARIA DAS DORES ARSENIO DE",
            ultimoNome: "SOUSA",
            dataNascimento: "19/11/1968",
            numeroPassaporte: "N3471854",
            dataExpiracaoPassaporte: "05/01/2028",
            telefone: "921310257",
            email: "23jumar@tohru.org",
            codigoPais: "244",
            genero: "Female", // Masculino
            nacionalidade: "Angola"
        },
{
            nome: "SCHENGUEM FILOMENO",
            primeiroNome: "FILOMENO HENRIQUE C MENDONCA DA",
            ultimoNome: "SILVA",
            dataNascimento: "08/11/1956",
            numeroPassaporte: "N2023526",
            dataExpiracaoPassaporte: "03/06/2026",
            telefone: "921310257",
            email: "23jumar@tohru.org",
            codigoPais: "244",
            genero: "Male", // Masculino
            nacionalidade: "Angola"
        },
{
            nome: "NACIONAL ZAINAO",
            primeiroNome: "ZAINAO PEDRO",
            ultimoNome: "JOAO",
            dataNascimento: "15/07/2000",
            numeroPassaporte: "N2969329",
            dataExpiracaoPassaporte: "08/02/2033",
            telefone: "951140455",
            email: "23jumar@tohru.org",
            codigoPais: "244",
            genero: "Male", // Feminino
            nacionalidade: "Angola"
        },
        {
            nome: "SCHENGEN ELIESER",
            primeiroNome: "ELIESER BELZANY DIAS DA",
            ultimoNome: "SILVA",
            dataNascimento: "23/05/1991",
            numeroPassaporte: "N3047039",
            dataExpiracaoPassaporte: "18/05/2038",
            telefone: "951140455",
            email: "23jumar@tohru.org",
            codigoPais: "244",
            genero: "Male", // Masculino
            nacionalidade: "Angola"
        },
        {
            nome: "NACIONAL JÉSSICA",
            primeiroNome: "JESSICA MARIA DE",
            ultimoNome: "SOUSA",
            dataNascimento: "02/05/1993",
            numeroPassaporte: "N3615235",
            dataExpiracaoPassaporte: "24/03/2040",
            telefone: "951140455",
            email: "23jumar@tohru.org",
            codigoPais: "244",
            genero: "Female", // Feminino
            nacionalidade: "Angola"
        }
    ];

    // Função para remover acentos dos textos
    function removerAcentos(texto) {
        return texto.normalize("NFD").replace(/[\u0300-\u036f]/g, "");
    }

    // Função para preencher o formulário com base no perfil selecionado
    async function preencherFormulario(perfil) {
        const mapCampos = {
            primeiroNome: "input[placeholder='Enter your first name']",
            ultimoNome: "input[placeholder='Please enter last name.']",
            dataNascimento: "input[placeholder='Please select the date']",
            numeroPassaporte: "input[placeholder='Enter passport number']",
            dataExpiracaoPassaporte: "#passportExpirtyDate",
            codigoPais: "input[placeholder='44']",
            telefone: "input[placeholder='012345648382']",
            email: "input[placeholder='Enter Email Address']"
        };

        // Preencher os campos comuns
        for (const campo in mapCampos) {
            const input = document.querySelector(mapCampos[campo]);
            if (input && perfil[campo]) {
                // Remover acentos dos nomes
                const valor = ["primeiroNome", "ultimoNome"].includes(campo)
                    ? removerAcentos(perfil[campo])
                    : perfil[campo];

                input.value = valor;
                input.dispatchEvent(new Event('input', { bubbles: true }));
            }
        }

        // Preencher gênero
        await selecionarOpcao("mat-select#mat-select-6", perfil.genero);

        // Preencher nacionalidade
        await selecionarOpcao("mat-select#mat-select-8", perfil.nacionalidade);

        alert(`Campos preenchidos com sucesso para o perfil: ${perfil.nome}!`);
    }

    // Função para selecionar opções em <mat-select>
    async function selecionarOpcao(seletor, valor) {
        const select = document.querySelector(seletor);
        if (select) {
            select.click(); // Abre o dropdown
            await esperar(300);

            const opcoes = Array.from(document.querySelectorAll("mat-option"));
            const opcaoCorreta = opcoes.find(opt => opt.textContent.trim().toUpperCase() === valor.toUpperCase());
            if (opcaoCorreta) {
                opcaoCorreta.click(); // Seleciona a opção
                await esperar(200);
            } else {
                console.error(`Opção "${valor}" não encontrada no seletor "${seletor}"`);
            }
        }
    }

    // Função de espera para simular interação humana
    const esperar = ms => new Promise(resolve => setTimeout(resolve, ms));

    // Adicionar barra lateral de perfis
    function addProfileSidebar() {
        const sidebar = document.createElement('div');
        sidebar.id = "profileSidebar";
        sidebar.style.cssText = `
            position: fixed;
            top: 10%;
            right: 0;
            z-index: 9999;
            background: rgba(255, 255, 255, 0.95);
            width: 200px;
            padding: 10px;
            border-radius: 5px 0 0 5px;
            box-shadow: -3px 0 5px rgba(0, 0, 0, 0.2);
            display: none;
        `;
        sidebar.innerHTML = `<h3 style="text-align: center;">Escolher Perfil</h3>`;
        document.body.appendChild(sidebar);

        perfis.forEach((perfil) => {
            const button = document.createElement('button');
            button.textContent = perfil.nome;
            button.style.cssText = `
                display: block;
                margin: 5px auto;
                padding: 8px;
                width: 90%;
                background: #0056b3;
                color: white;
                border: none;
                border-radius: 5px;
                cursor: pointer;
            `;
            button.addEventListener('click', () => preencherFormulario(perfil));
            sidebar.appendChild(button);
        });
    }

    // Adicionar botão flutuante para abrir/fechar a barra lateral
    function addFloatingButton() {
        const toggleButton = document.createElement('button');
        toggleButton.textContent = "Perfis";
        toggleButton.style.cssText = `
            position: fixed;
            top: 10px;
            right: 10px;
            z-index: 10000;
            background: #0056b3;
            color: white;
            border: none;
            border-radius: 5px;
            padding: 10px 15px;
            cursor: pointer;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
        `;
        toggleButton.addEventListener('click', () => {
            const sidebar = document.getElementById("profileSidebar");
            sidebar.style.display = sidebar.style.display === "none" ? "block" : "none";
        });
        document.body.appendChild(toggleButton);
    }

    // Executar ao carregar a página
    window.addEventListener('load', () => {
        addProfileSidebar();
        addFloatingButton();
    });
})();