# ARA 2655 · Mountaineer · Canyons — Usage Guide

## English

### What this agent does
ARA 2655 is a local-first, trilingual (EN/PT/ES) earth and climate agent that acts as a mountaineer for canyon country. It helps you plan rim-to-river descents and climbs back out by reasoning about elevation change, exposure, shade windows, water carrying capacity, loose-rock sections, and turnaround times. Everything runs in the single `index.html` page in your browser: no account, no server, and no data leaves your device.

### Quick start
1. Open `index.html` locally or through the published GitHub Pages site.
2. Choose your language (EN, PT, or ES) — every label, hint, and result updates immediately.
3. Describe the canyon objective: rim elevation, river elevation, route distance, and the steepest section you expect.
4. Enter conditions: start time, forecast temperature, wind, recent rain upstream, and how much water you can carry.
5. Read the plan: estimated descent and ascent times, heat-exposure windows, water checkpoints, and a firm turnaround time.

### Reading the plan
- **Descent budget** assumes controlled pacing on switchbacks and slower movement on scree; descending is rarely the hard part — budget at least twice the descent time for the climb out.
- **Shade windows** matter more than distance in deep canyons: a shaded wall at midday can be 10 °C cooler than the sunlit opposite wall, so the agent prefers routes and rest stops on the shaded side.
- **Water checkpoints** are placed by elevation bands, not just kilometres, because consumption rises sharply on the final, hottest climb to the rim.
- **Turnaround time** is non-negotiable: if you reach it below the rim, you start climbing out regardless of how close the river looks.

### Safety rules the agent enforces
- Never enter a narrow canyon when rain is forecast anywhere in its upstream catchment — flash floods arrive under blue skies.
- Carry more water than the estimate; there is no refill between rim and river unless a verified spring is marked.
- Tell someone your route and turnaround time, and check in when you regain the rim.
- If rockfall, lightning, or a member of the party struggling appears, the plan is void: retreat to the safest wide, high ground.

### Offline and privacy
The page is fully self-contained, so it works from a downloaded copy at a trailhead with no signal. Inputs stay in memory/local storage on your device; clearing site data erases them.

### Troubleshooting
- **Blank page:** use a modern browser with JavaScript enabled and open the file directly, not inside a zip preview.
- **Numbers look wrong:** check units (metres vs feet) and that rim elevation is higher than river elevation.
- **Language did not switch:** reload once; the choice is stored locally and applied on load.

## Português

### O que este agente faz
O ARA 2655 é um agente de terra e clima local-first e trilíngue (EN/PT/ES) que atua como montanhista em região de cânions. Ele ajuda a planejar descidas da borda ao rio e a subida de volta, considerando desnível, exposição, janelas de sombra, capacidade de água, trechos de pedra solta e horário limite de retorno. Tudo roda na página única `index.html` no seu navegador: sem conta, sem servidor e sem enviar dados.

### Início rápido
1. Abra `index.html` localmente ou pelo site publicado no GitHub Pages.
2. Escolha o idioma (EN, PT ou ES) — rótulos, dicas e resultados mudam na hora.
3. Descreva o objetivo: altitude da borda, altitude do rio, distância da rota e o trecho mais íngreme esperado.
4. Informe as condições: horário de início, temperatura prevista, vento, chuva recente a montante e quanta água você consegue carregar.
5. Leia o plano: tempos estimados de descida e subida, janelas de exposição ao calor, pontos de controle de água e um horário firme de retorno.

### Como ler o plano
- **Orçamento de descida** supõe ritmo controlado nas curvas e mais lento no cascalho; descer raramente é o difícil — reserve pelo menos o dobro do tempo de descida para subir.
- **Janelas de sombra** importam mais que a distância em cânions profundos: uma parede sombreada ao meio-dia pode estar 10 °C mais fria que a parede oposta ao sol, então o agente prefere rotas e descansos no lado sombreado.
- **Pontos de água** são definidos por faixas de altitude, não só por quilômetros, porque o consumo dispara na subida final e mais quente até a borda.
- **Horário de retorno** é inegociável: se ele chegar e você estiver abaixo da borda, comece a subir, não importa quão perto o rio pareça.

### Regras de segurança
- Nunca entre em um cânion estreito com previsão de chuva em qualquer ponto da bacia a montante — enchentes relâmpago chegam sob céu azul.
- Leve mais água que a estimativa; não há reposição entre a borda e o rio, salvo fonte verificada marcada.
- Avise alguém sobre rota e horário de retorno e confirme ao voltar à borda.
- Queda de pedras, raios ou alguém do grupo em dificuldade anulam o plano: recue para o terreno alto e amplo mais seguro.

### Offline e privacidade
A página é autossuficiente e funciona a partir de uma cópia baixada, sem sinal na trilha. As entradas ficam na memória/armazenamento local do aparelho; limpar os dados do site as apaga.

### Problemas comuns
- **Página em branco:** use navegador moderno com JavaScript e abra o arquivo direto, não na prévia de um zip.
- **Números estranhos:** confira as unidades (metros vs pés) e se a borda está acima do rio.
- **Idioma não mudou:** recarregue uma vez; a escolha é guardada localmente.

## Español

### Qué hace este agente
ARA 2655 es un agente de tierra y clima local-first y trilingüe (EN/PT/ES) que actúa como montañero en tierra de cañones. Ayuda a planificar descensos del borde al río y la subida de regreso considerando desnivel, exposición, ventanas de sombra, capacidad de agua, tramos de roca suelta y hora límite de retorno. Todo funciona en la página única `index.html` en tu navegador: sin cuenta, sin servidor y sin enviar datos.

### Inicio rápido
1. Abre `index.html` localmente o en el sitio publicado en GitHub Pages.
2. Elige el idioma (EN, PT o ES): etiquetas, consejos y resultados cambian al instante.
3. Describe el objetivo: altitud del borde, altitud del río, distancia de la ruta y el tramo más empinado previsto.
4. Indica las condiciones: hora de inicio, temperatura prevista, viento, lluvia reciente aguas arriba y cuánta agua puedes cargar.
5. Lee el plan: tiempos estimados de descenso y ascenso, ventanas de exposición al calor, puntos de control de agua y una hora firme de retorno.

### Cómo leer el plan
- **Presupuesto de descenso** supone ritmo controlado en las curvas y más lento en la pedrera; bajar rara vez es lo difícil: reserva al menos el doble del tiempo de descenso para subir.
- **Las ventanas de sombra** importan más que la distancia en cañones profundos: una pared en sombra al mediodía puede estar 10 °C más fría que la pared opuesta al sol.
- **Los puntos de agua** se fijan por bandas de altitud, no solo por kilómetros, porque el consumo se dispara en la subida final y más calurosa al borde.
- **La hora de retorno** es innegociable: si llega y estás bajo el borde, empieza a subir aunque el río parezca cerca.

### Reglas de seguridad
- Nunca entres en un cañón estrecho con lluvia prevista en cualquier punto de la cuenca aguas arriba: las crecidas repentinas llegan con cielo azul.
- Lleva más agua que la estimación; no hay recarga entre el borde y el río salvo fuente verificada marcada.
- Avisa a alguien de tu ruta y hora de retorno y confirma al volver al borde.
- Caída de rocas, rayos o alguien del grupo en dificultad anulan el plan: retrocede al terreno alto y amplio más seguro.

### Sin conexión y privacidad
La página es autosuficiente y funciona desde una copia descargada sin señal en el sendero. Las entradas quedan en la memoria/almacenamiento local; borrar los datos del sitio las elimina.

### Problemas frecuentes
- **Página en blanco:** usa un navegador moderno con JavaScript y abre el archivo directamente, no en la vista previa de un zip.
- **Números extraños:** revisa las unidades (metros vs pies) y que el borde esté sobre el río.
- **El idioma no cambió:** recarga una vez; la elección se guarda localmente.
