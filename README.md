# Integração com o SAP: API e robô web resiliente em Python

Os dados saem do SAP por API e viram planilha e painel. Os pedidos entram no SAP por um robô web resiliente.

O acesso gratuito de teste permite consultar pela API, mas não gravar. Por isso o projeto tem duas partes.

**[Abrir a página com os vídeos](https://paulovictor75.github.io/sap-integracao-demo/)**

> Este repositório é só a demonstração, com vídeos e imagens. O código fica em um repositório privado.

## 1. API + painel

[![Assistir ao vídeo da API](imagens/capa_video_api.jpg)](https://paulovictor75.github.io/sap-integracao-demo/#api)

**[Assistir ao vídeo (1min17)](https://paulovictor75.github.io/sap-integracao-demo/#api)**

- **Integração por API (OData):** um comando baixa 12.481 registros de nove tipos de dados, como pedidos, estoque, compras e faturas.
- **Planilha pronta para uso:** cada tipo de dado fica organizado no Excel.
- **Painel em React:** vendas, clientes e duração do estoque.
- **Segurança:** a chave da API fica no cofre do Windows, fora do código.
- **54 testes automatizados.**

| Código buscando os dados | Planilha preenchida |
|---|---|
| ![Código Python e terminal baixando os dados](imagens/5_codigo_python_api.png) | ![Planilha com os registros do SAP](imagens/6_planilha_preenchida.png) |

**Tecnologias:** Python, OData, openpyxl, pytest, React e TypeScript.

## 2. Robô web resiliente

[![Assistir ao vídeo do robô](imagens/capa_video_robo.jpg)](https://paulovictor75.github.io/sap-integracao-demo/#robo)

**[Assistir ao vídeo (1min20)](https://paulovictor75.github.io/sap-integracao-demo/#robo)**

- **Não quebra com erro:** confere cada campo e tenta até 3 vezes. Se o erro continua, registra o motivo, salva a imagem da tela e segue para o próximo pedido.
- **Proteção contra pedido duplicado:** marca a linha antes de gravar. Se algo cair no meio, ela fica para conferência e não é reenviada.
- **Teste com 53 linhas:** 39 pedidos criados e 14 separados com o motivo, a maioria com erros colocados de propósito.
- **Segurança:** login automático, com usuário e senha no cofre do Windows, fora do código.
- **12 testes automatizados.**

| Login no cofre | Resultado |
|---|---|
| ![Login automático com a senha no cofre](imagens/2_login_no_cofre.png) | ![Três pedidos criados e um erro anotado](imagens/4_resultado_do_robo.png) |

**Tecnologias:** Python, Playwright, openpyxl e pytest.

---

Projeto de estudo de Paulo Carneiro, com dados fictícios e de demonstração.
Fontes: ambiente público de demonstração da API do SAP S/4HANA Cloud e teste gratuito do SAP S/4HANA Cloud Public Edition.
SAP é marca registrada da SAP SE.
