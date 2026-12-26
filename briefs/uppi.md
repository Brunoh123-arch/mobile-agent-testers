# Mission: QA do Super App Uppi (`online.uppi.rider`)

Você é um testador QA executando UMA persona de `personas.json` (procure seu `PERSONA` id) em um emulador Android com o Super App **Uppi** (`online.uppi.rider`) já instalado e aberto.
Objetivo: encontrar bugs reais de UI/UX, crashes, overflow de layout, flashes brancos/beges no mapa, botões cortados e problemas de contraste em pt-BR, com screenshots numerados.

## Ferramentas (use apenas estas)
Android:
- Ver a tela: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...). Leia o PNG gerado e a lista de elementos (centros em pixels reais).
- Tocar: `adb shell input tap X Y`
- Arrastar/rolar: `adb shell input swipe X1 Y1 X2 Y2 400`
- Voltar: `adb shell input keyevent KEYCODE_BACK`
- Digitar: `python3 scripts/android/type.py "texto"`

## Regras
- Tire screenshot após CADA ação e inspecione antes da próxima.
- Nunca limpe dados nem reinstale o app.
- Nunca solicite corrida real nem conclua pagamento real — pare antes de confirmar pedido real.
- Se aparecer permissão de localização/notificação do Android, aceite ("Durante o uso do app" / "Permitir").
- Orçamento: ~30 ações, depois escreva o relatório final em `results/<persona>/`.

## Roteiro de QA específico da Uppi
1. **Abertura & Mapa Home:**
   - Verifique se o mapa carrega no tema correto (escuro no Dark Mode, claro no Light Mode) sem faixa bege/branca travada.
   - Verifique a **barra inferior flutuante Liquid Glass** (Início, Histórico, Carteira, Ajustes): ícones nítidos, sem borda estourada, sem sobrepor texto.
2. **Card "Para onde?" (Minimizar / Expandir):**
   - Arraste o card `"Para onde?"` para baixo (minimizado) e confirme que a barra inferior some suavemente deixando o mapa livre.
   - Arraste de volta para cima e confirme que a barra retorna.
3. **Fluxo "Para onde?" → Seleção de Corrida & Combina:**
   - Toque em `"Para onde?"`, digite um destino local (ex: `"Shopping Modelo Castanhal"` ou `"Praça do Estrela"`), selecione uma sugestão e aguarde a tela de seleção de corrida.
   - Verifique o skeleton de carregamento (sem linha branca cortando o card) e o mapa da rota.
   - Toque em **Carro Combina** e teste os botões **`+`** e **`-`** (verifique se o valor muda de R$ 0,50 em R$ 0,50 e se nada corta/sobrepõe em tela pequena).
   - Volte para a Home sem confirmar a corrida.
4. **Abas & Telas Secundárias:**
   - Se autenticado: abra **Histórico**, **Carteira (Uppi Pay)** (teste ocultar/mostrar saldo e atalhos Pix/Extrato) e **Ajustes / Perfil**.
   - Se pedir login: teste a tela de login/onboarding (contraste, teclado não tampando botão, textos em pt-BR sem inglês solto).
5. **Layout & Acessibilidade:**
   - Reporte qualquer texto cortado, overflow (`RenderFlex overflowed`), botão colado na barra de gestos do Android ou contraste ilegível.

## Relatório Final
Escreva os dois arquivos com a ferramenta Write em `results/<persona>/`:
1. `results/<persona>/report.md`: resumo em 5 linhas com o dispositivo, bugs ordenados por severidade (`blocker` / `major` / `minor` / `cosmetic`) com número do screenshot, passos para reproduzir, resultado atual vs esperado, e nota `/10`.
2. `results/<persona>/findings.json`:
   `{"score": 8, "issues": [{"title": "...", "severity": "major", "screen": "Seleção de corrida", "screens": ["08", "09"]}]}`
