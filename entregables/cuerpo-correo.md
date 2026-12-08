Respetado profesor Jorge Eduardo:

En nombre del grupo 5 (capítulo 18, Programación probabilística), envío la entrega del proyecto final del curso. Adjunto los entregables comprimidos y a continuación la información solicitada.

Integrantes del grupo y rol en la construcción del aplicativo:
Miguel Angel Buitrago Castillo - Desarrollo e implementación del código de simulación.
Tomas Alejandro Bermúdez Guáqueta - Elaboración del marco teórico, la descripción del problema y el manual de usuario y manual técnico.
Juan Sebastian Rodriguez Chiquiza - Elaboración de la justificación del problema y el diseño de la solución.
Adrian Alexander Benavides Caguasango - Elaboración y modificación del documento de experimentación y análisis de resultados.
Juan Jose Alvarez Lozano - Elaboración y modificación del documento de experimentación y análisis de resultados.
Michael Daniels Oviedo Quiroga - Elaboración y modificación del documento de experimentación y análisis de resultados.

Título: Emparejamiento y detección de smurfs con modelos probabilísticos de universo abierto.

Resumen:
En un juego competitivo 5 contra 5, el emparejador arma partidas parejas usando la calificación de cada cuenta. El problema es que la calificación es por cuenta, pero la habilidad es de las personas, y el sistema no sabe cuántas personas hay ni de quién es cada cuenta. Un smurf aprovecha esto: alguien muy hábil juega desde una cuenta nueva, gana sin esfuerzo y deja partidas desbalanceadas hasta que el sistema lo ubica. Es la incertidumbre de existencia e identidad del capítulo 18 de Artificial Intelligence: A Modern Approach. Modelamos el mundo como un programa generativo y preguntamos cuatro cosas: qué tan bien recupera cada sistema la habilidad real, en cuántas partidas ubica a un smurf, si se puede inferir qué cuentas son secundarias y de quién, y qué pasa cuando las estadísticas de cada partida dicen tan poco como en datos reales. En Python, usando solo la biblioteca estándar, programamos desde cero un lenguaje probabilístico con sample/observe y su inferencia (ponderación de verosimilitud y MCMC sobre trazas), un modelo de universo abierto con un número desconocido de personas, una calificación bayesiana en línea con filtro de Kalman, y un MCMC de identidad. Lo probamos en cinco escenarios de simulación y con datos reales de League of Legends tomados de la API de Riot. La calificación bayesiana ubica a los smurfs antes que Elo, y la identidad ayuda cuando las estadísticas son débiles; pero sobre datos reales no logra separarse de un control placebo.

Quedamos atentos
