# SEOS JARVIS — v0.1

Assistente pessoal de IA para Windows 10/11.

> **Estado:** a lógica (agente, permissões, memória, API, Gmail) tem testes automáticos feitos em Linux
> com serviços simulados. **A interface, o controlo do Windows, a voz e o .exe ainda não foram
> executados num Windows.** A primeira compilação é o primeiro teste real: se algo falhar, envia o erro.

## Criar o SEOS-JARVIS.exe
1. Instala o [Python 3.12](https://www.python.org/downloads/windows/) (com o "py launcher").
2. Opcional, para o instalador: [Inno Setup 6](https://jrsoftware.org/isdl.php).
3. Extrai esta pasta e faz duplo clique em **CONSTRUIR.bat** (precisa de internet).
4. Resultado: `dist\SEOS-JARVIS\SEOS-JARVIS.exe` (copiar a **pasta toda**) e `dist\SEOS-JARVIS-Setup.exe`.

Alternativa sem instalar nada: coloca o projeto num repositório GitHub; o separador *Actions* compila e
disponibiliza o resultado para descarregar.

Para experimentar sem compilar: `py -3.12 -m pip install -r requirements.txt` e `py -3.12 main.py`.

O computador final não precisa de Python nem de Claude Code. O executável não é assinado digitalmente,
por isso o SmartScreen pode avisar.

## Configuração
- **IA:** Definições > IA > chave da API Claude (criada na Claude Console; é paga por utilização) >
  *Testar ligação*. Em alternativa, Ollama com um modelo que suporte ferramentas (sem visão garantida).
- **Gmail:** na Google Cloud Console cria um projeto, ativa a *Gmail API*, configura o ecrã de
  consentimento (adiciona o teu e-mail como utilizador de teste), cria um *OAuth client ID* do tipo
  **Desktop app**, cola ID e Secret em Definições > E-mail e carrega em *Ligar conta Google*.
  Em modo de teste a Google obriga a voltar a autorizar ao fim de 7 dias.
- **Voz:** o modelo de reconhecimento é descarregado na primeira utilização. As vozes são as do Windows
  (podes instalar vozes pt-PT em Definições do Windows > Hora e idioma > Voz).
- **Browser automatizado:** usa o Microsoft Edge instalado, num perfil separado.
- **OCR (opcional):** instala o Tesseract. Sem ele o JARVIS usa a visão da IA.

## Atalhos
| Atalho | Ação |
|---|---|
| Ctrl+Alt+J | Falar |
| Ctrl+Alt+End | Paragem de emergência |
| Rato num canto do ecrã | Aborta o controlo do rato |

## Segurança
- Risco alto (apagar, enviar, comandos, executáveis) pede sempre confirmação. Risco médio: configurável.
- E-mails, páginas, ficheiros e texto no ecrã são tratados como dados não fidedignos. Isto reduz o risco
  de *prompt injection*, mas não o elimina: lê o que autorizas.
- A classificação de cliques baseia-se no nome do elemento e não é infalível.
- Chaves e tokens são encriptados com a DPAPI do Windows. Apagar ficheiros envia-os para a Reciclagem.
- **Privacidade:** pedidos, memórias, capturas de ecrã e conteúdo de e-mails usados numa tarefa são
  enviados ao fornecedor de IA escolhido. O histórico local não é encriptado.

## Limitações da v0.1
- Controlo visual apenas no monitor principal.
- Aplicações abertas como administrador não podem ser controladas.
- Não se interrompe a fala por voz (usa *Falar*, *Parar* ou o atalho).
- A palavra de ativação usa transcrição (Whisper), não um motor dedicado: gasta mais CPU em escuta contínua.
- Respostas sem *streaming*.
- Sem instalação de modelos locais de voz neural.

## Estrutura
`jarvis/` → `core`, `ai`, `agent`, `automation`, `computer_vision`, `voice`, `memory`, `mail`,
`security`, `settings`, `interface`. Testes em `tests/`. Dados do utilizador em `%APPDATA%\SEOS-JARVIS`.
