# Black Iris 👁

Gerenciador de tarefas turbinado para Windows 10/11, que também transforma o celular num painel de controle do PC.

## ⬇ Baixar

Vá em **[Releases](../../releases/latest)** e baixe o arquivo **`BlackIris-Setup-x.y.z.exe`** (em "Assets").

## Instalar

1. Abra o `BlackIris-Setup`.
2. O Windows pode mostrar **"O Windows protegeu o computador"**, porque o instalador ainda não tem assinatura digital paga. Clique em **Mais informações → Executar assim mesmo**.
3. Aceite o pedido de administrador. Ele é necessário pra ler a temperatura da CPU e fechar alguns processos.
4. Na primeira vez abre um assistente que detecta o teu PC e configura tudo sozinho.

## O que ele faz

- **Monitor:** CPU, GPU (NVIDIA/AMD/Intel), RAM, temperaturas, SSD, rede e bateria
- **Processos:** apps abertos e em segundo plano, com botão pra fechar
- **Histórico:** picos de temperatura, quedas de internet, telas azuis e apps que travaram
- **Segurança:** aponta processos suspeitos, lista o que abre com o Windows e limpa sobras de programas desinstalados
- **Painel no celular:** Control Deck, música e volume, timers, notas. Funciona fora de casa com o Tailscale.

## Deu problema?

Me manda os arquivos `erro.log` e `inicio.log` que ficam em `%APPDATA%\BlackIris` (cole esse endereço na barra do Explorador de Arquivos).

> Versão de testes. O código-fonte é privado; aqui ficam só os instaladores.
