\documentclass[11pt]{article}

% ============================================================
%  SKETCH / TEMPLATE — Entrega: Brainstorming, Convergencia,
%  Empathy Maps y Personas
%  Nota: este .tex es un ESQUELETO para llenar contenido.
%  Si el destino final es la Wiki de GitHub (que usa Markdown),
%  puedes compilar este documento a PDF y adjuntarlo, o
%  convertir el texto final a Markdown (los títulos \section
%  pasan a "##", etc.).
% ============================================================

\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}
\usepackage{graphicx}
\usepackage{geometry}
\usepackage{enumitem}
\usepackage{hyperref}
\usepackage{xcolor}
\usepackage{float}

\geometry{margin=2.5cm}
\hypersetup{colorlinks=true, linkcolor=blue, urlcolor=blue}

\title{Entrega: Brainstorming, Ideación, Empathy Maps y Personas}
\author{[Nombre del equipo] \\ [Integrantes]}
\date{\today}

\begin{document}

\maketitle
\tableofcontents
\newpage

% ============================================================
\section{Proceso de Brainstorming y Soluciones (1 punto)}
% ============================================================

\subsection{Contexto y punto de partida}
% Referenciar las situaciones, journey maps y entrevistas del reporte entregado.
Las ideas generadas en esta sesión de brainstorming parten directamente de:
\begin{itemize}
    \item Las \textbf{situaciones} identificadas en el reporte entregado (Sección X).
    \item Los \textbf{journey maps} construidos previamente (Sección X).
    \item Los hallazgos de las \textbf{entrevistas} realizadas (Sección X).
\end{itemize}

\subsection{Procedimiento seguido}
% Describir la técnica de brainstorming usada (ej. brainwriting, SCAMPER, Crazy 8s, etc.)
\begin{enumerate}
    \item [Paso 1: preparación — reunión de insights, formulación del "How Might We"...]
    \item [Paso 2: generación individual/grupal de ideas...]
    \item [Paso 3: agrupación y depuración de ideas...]
    \item [Paso 4: identificación de posibles "smart features"...]
\end{enumerate}

\subsection{Soluciones generadas}
% Listar cada solución y de qué situación/journey map/entrevista proviene.
\begin{enumerate}[label=\textbf{Solución \arabic*:}]
    \item [Nombre de la solución] — origen: [situación / journey map / entrevista].
    \begin{itemize}
        \item Descripción breve.
        \item \textbf{Smart feature incluida:} [ej. recomendaciones automáticas, notificaciones inteligentes, IA generativa, etc.]
    \end{itemize}
    \item [Solución 2] — origen: ...
    \item [Solución 3] — origen: ...
    % Agregar tantas soluciones como se hayan generado
\end{enumerate}

\subsection{Evidencia del ejercicio}
% Insertar capturas de pantalla del tablero de brainstorming (Miro, Figma, post-its, etc.)
\begin{figure}[H]
    \centering
    % \includegraphics[width=0.8\textwidth]{brainstorming_evidencia_1.png}
    \caption{Evidencia del proceso de brainstorming — [descripción].}
    \label{fig:brainstorming1}
\end{figure}

\begin{figure}[H]
    \centering
    % \includegraphics[width=0.8\textwidth]{brainstorming_evidencia_2.png}
    \caption{Evidencia adicional — [descripción].}
    \label{fig:brainstorming2}
\end{figure}

\newpage
% ============================================================
\section{Proceso de Decisión: Convergencia y Divergencia (1 punto)}
% ============================================================

\subsection{Técnica utilizada}
% Nombrar explícitamente la técnica vista en clase (ej. Dot Voting, Matriz de Impacto/Esfuerzo,
% Now-How-Wow, etc.)
Para seleccionar la idea a desarrollar durante el semestre se utilizó la técnica
de \textbf{[nombre de la técnica de convergencia/divergencia vista en clase]}.

\subsection{Aplicación del proceso}
\begin{enumerate}
    \item \textbf{Divergencia:} [cómo se amplió el abanico de opciones — todas las soluciones del punto 1].
    \item \textbf{Criterios de evaluación:} [ej. viabilidad, impacto, factibilidad técnica, alineación con el usuario].
    \item \textbf{Convergencia:} [cómo se filtraron/priorizaron las ideas hasta llegar a una sola].
    \item \textbf{Resultado:} [idea seleccionada final].
\end{enumerate}

\subsection{Justificación de la idea seleccionada}
% Explicar por qué esta idea fue la ganadora frente a las demás.
[Justificación basada en los criterios anteriores y en los insights de usuario.]

\subsection{Evidencia}
\begin{figure}[H]
    \centering
    % \includegraphics[width=0.8\textwidth]{matriz_decision.png}
    \caption{Matriz / tablero de decisión utilizado para converger en la idea final.}
    \label{fig:decision}
\end{figure}

\newpage
% ============================================================
\section{Empathy Maps (2 puntos)}
% ============================================================

% Duplicar esta subsección tantas veces como usuarios prospectivos se requiera
% (equipos de 6 y 5 -> mínimo 5 mapas; equipos de 4 -> mínimo 4; equipos de 3 -> mínimo 3)

\subsection{Empathy Map — Usuario Prospectivo 1: [Nombre/Rol]}
\begin{description}
    \item[Qué piensa y siente:] [respuesta]
    \item[Qué ve:] [respuesta]
    \item[Qué dice y hace:] [respuesta]
    \item[Qué oye:] [respuesta]
    \item[Dolores (Pains):] [respuesta]
    \item[Ganancias (Gains):] [respuesta]
\end{description}

\begin{figure}[H]
    \centering
    % \includegraphics[width=0.7\textwidth]{empathy_map_1.png}
    \caption{Empathy map — Usuario 1: [Nombre/Rol].}
\end{figure}

\subsection{Empathy Map — Usuario Prospectivo 2: [Nombre/Rol]}
\begin{description}
    \item[Qué piensa y siente:] [respuesta]
    \item[Qué ve:] [respuesta]
    \item[Qué dice y hace:] [respuesta]
    \item[Qué oye:] [respuesta]
    \item[Dolores (Pains):] [respuesta]
    \item[Ganancias (Gains):] [respuesta]
\end{description}

\begin{figure}[H]
    \centering
    % \includegraphics[width=0.7\textwidth]{empathy_map_2.png}
    \caption{Empathy map — Usuario 2: [Nombre/Rol].}
\end{figure}

% --- Repetir bloque anterior (subsección + description + figure) para cada
%     usuario adicional hasta cumplir el mínimo requerido según el tamaño
%     del equipo (3, 4 o 5 mapas) ---

\subsection{Empathy Map — Usuario Prospectivo N: [Nombre/Rol]}
\begin{description}
    \item[Qué piensa y siente:] [respuesta]
    \item[Qué ve:] [respuesta]
    \item[Qué dice y hace:] [respuesta]
    \item[Qué oye:] [respuesta]
    \item[Dolores (Pains):] [respuesta]
    \item[Ganancias (Gains):] [respuesta]
\end{description}

\begin{figure}[H]
    \centering
    % \includegraphics[width=0.7\textwidth]{empathy_map_n.png}
    \caption{Empathy map — Usuario N: [Nombre/Rol].}
\end{figure}

\newpage
% ============================================================
\section{Personas (3 puntos)}
% ============================================================

% Duplicar esta subsección para cada persona identificada
% (usualmente el número de personas se deriva de los clusters de empathy maps)

\subsection{Persona 1: [Nombre ficticio]}
\begin{description}
    \item[Edad / Ocupación:] [dato]
    \item[Contexto / Background:] [descripción breve]
    \item[Objetivos (Goals):] [qué busca lograr]
    \item[Frustraciones (Frustrations):] [principales dolores]
    \item[Motivaciones:] [qué la impulsa]
    \item[Comportamientos clave:] [hábitos relevantes]
    \item[Cita representativa:] ``[frase que resuma su necesidad]''
\end{description}

\begin{figure}[H]
    \centering
    % \includegraphics[width=0.7\textwidth]{persona_1.png}
    \caption{Persona 1 — [Nombre ficticio].}
\end{figure}

\subsection{Persona 2: [Nombre ficticio]}
\begin{description}
    \item[Edad / Ocupación:] [dato]
    \item[Contexto / Background:] [descripción breve]
    \item[Objetivos (Goals):] [qué busca lograr]
    \item[Frustraciones (Frustrations):] [principales dolores]
    \item[Motivaciones:] [qué la impulsa]
    \item[Comportamientos clave:] [hábitos relevantes]
    \item[Cita representativa:] ``[frase que resuma su necesidad]''
\end{description}

\begin{figure}[H]
    \centering
    % \includegraphics[width=0.7\textwidth]{persona_2.png}
    \caption{Persona 2 — [Nombre ficticio].}
\end{figure}

% --- Repetir para cada persona adicional identificada ---

\end{document}