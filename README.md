# Hélios · Radar de Demanda

Shows, festivais, feriados, provas e jogos da agenda futura, com a previsão do tempo por praça. Revenue · Grupo JCA.

- O catálogo reúne eventos futuros e em andamento. A pressão de demanda é uma estimativa editorial baseada no porte e nas datas dos eventos.
- Fotos com miniaturas de 160 × 160 e capas de 1.600 × 704 pixels, com crédito na ficha do evento.
- O HELIOS lê `data/eventos.json` e abre esta página na aba Demanda (`?embed=1&tema=escuro|claro&dia=AAAA-MM-DD&praca=Cidade`).
- Tempo: Open-Meteo (previsão de 14 dias, atualizada a cada 30 min, e registro histórico).
- Abas: Visão geral, Demanda (calendário e destaques), Previsão (uma praça por vez) e Agenda.
- Programações locais de uma mesma ocasião nacional aparecem na ficha do evento, com datas e fontes por praça.
- `calendario.html`: versão de reunião, só o calendário do ano com mapa de calor (azul → laranja → vermelho) e PDF de uma página por mês. Lê o mesmo `data/eventos.json` (`?ano=2027`, `?mes=7`, `?tema=claro`).
