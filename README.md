<div align="center">

# 🍅 Chronos Pomodoro

**Cronômetro de produtividade baseado na técnica Pomodoro, construído com React e TypeScript.**

![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-F59E0B?style=for-the-badge)

</div>

<!-- Quando existirem, mova a demo e a captura de tela para fora deste comentário
**[🔗 Acessar a demo](https://SEU-LINK)**

![Tela do Chronos Pomodoro](./docs/preview.png)
-->

## 🎯 A proposta

Trabalhar por horas sem pausas definidas cansa e torna difícil saber para onde o tempo foi. O Chronos Pomodoro propõe dividir o trabalho em ciclos de 25 minutos de foco e 5 de descanso, com uma pausa longa a cada quatro ciclos, e registrar o tempo dedicado a cada tarefa.

> **Status:** fase inicial. A base de desenvolvimento está pronta e o cronômetro é a próxima etapa.

## 🗺️ Roadmap

- [x] Base do projeto com Vite, React e TypeScript
- [x] React Compiler e ESLint configurados
- [ ] Cronômetro com foco, descanso curto e descanso longo
- [ ] Durações personalizáveis
- [ ] Histórico de sessões
- [ ] Tempo acumulado por tarefa
- [ ] Demo publicada online

## 🛠️ Stack e decisões técnicas

| Escolha | Por quê |
| --- | --- |
| **React 19** | Modelo de componentes e estado, adequado a uma tela que muda a cada segundo |
| **TypeScript 6** | Erros de tipo aparecem cedo, e o `build` só termina se a checagem passar |
| **Vite 8** | Atualização instantânea no desenvolvimento (HMR) e build otimizado |
| **React Compiler** | Memoização automática, com menos `useMemo` e `useCallback` escritos à mão |
| **ESLint 10** | Regras para TypeScript e para os Hooks do React |

## 🚀 Como rodar

**Pré-requisitos:** [Node.js](https://nodejs.org/) 22.13+ ou 24+ e [Git](https://git-scm.com/).

```bash
git clone https://github.com/gabrielmendes-dev1/Chronos-Pomodoro.git
cd Chronos-Pomodoro
npm install
npm run dev
```

Depois, acesse `http://localhost:5173` (ou o endereço exibido no terminal).

| Comando | O que faz |
| --- | --- |
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run build` | Checa os tipos e gera a versão de produção |
| `npm run preview` | Serve localmente a versão de produção |
| `npm run lint` | Analisa o código com o ESLint |

## 👨‍💻 Autor

**Gabriel Mendes** · [GitHub](https://github.com/gabrielmendes-dev1)
<!-- Para incluir o LinkedIn: · [LinkedIn](https://www.linkedin.com/in/SEU-USUARIO) -->