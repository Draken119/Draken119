<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,55:111111,100:1a1a1a&height=210&section=header&text=AYA&fontSize=72&fontAlign=50&fontAlignY=38&fontColor=ffffff&desc=Vini%20Moreira%20%C2%B7%20ciberseguran%C3%A7a%2C%20backend%20e%20automa%C3%A7%C3%A3o&descAlign=50&descAlignY=58&descColor=999999&animation=fadeIn" width="100%"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&duration=3000&pause=1000&color=A3A3A3&center=true&vCenter=true&width=640&lines=estudo+tecnologia+desde+os+14+anos;programo+no+celular.+sim%2C+de+verdade.;python+%2B+go+%7C+linux+%7C+pentest;se+n%C3%A3o+existe+a+ferramenta%2C+eu+fa%C3%A7o.)](https://git.io/typing-svg)

<br/>

[![Discord](https://img.shields.io/badge/Discord-dev.viniii-111111?style=for-the-badge&logo=discord&logoColor=aaaaaa)](https://discord.com/users/dev.viniii)
[![YouTube](https://img.shields.io/badge/YouTube-@ayamakee-111111?style=for-the-badge&logo=youtube&logoColor=aaaaaa)](https://www.youtube.com/@ayamakee)
![Profile views](https://komarev.com/ghpvc/?username=Draken119&label=visitas&color=111111&style=for-the-badge&labelColor=1a1a1a)

</div>

---

## Sobre mim

Meu nome é **Vini Moreira**, mas na internet eu sou o **Aya**.

Estudo tecnologia desde os 14 anos e, desde então, cibersegurança virou a parte que mais me prende. Não é só gostar de "hackear" — é a curiosidade de entender como um sistema funciona por dentro, onde ele falha e o que dá pra construir a partir disso. Protocolo, payload, requisição, permissão mal configurada... eu gosto de abrir a caixa e ver o mecanismo.

Grande parte do que eu faço nasce no celular. Programo no Android, usando o Termux como ambiente principal, e foi exatamente essa limitação que me obrigou a aprender do jeito difícil: quando a ferramenta pronta não roda no meu aparelho, eu estudo o problema e escrevo a minha. Foi assim que nasceu a minha lib, a **Cdriv**.

Hoje meu foco é backend, automação e segurança ofensiva em laboratório. Trabalho com Python e Go, monto bots e painéis de controle, automatizo servidor via SSH e passo boa parte do tempo estudando como APIs e protocolos se comportam de verdade — não só como a documentação diz que eles se comportam.

```text
nome        Vini Moreira (Aya)
foco        cibersegurança · backend · automação
ambiente    Android + Termux · Linux
desde       os 14 anos estudando tecnologia
```

### Como eu trabalho

- **Autodidata** — aprendo fuçando, testando e quebrando as coisas no meu próprio ambiente.
- **Disciplina** — estudo um pouco todo dia, mesmo quando o assunto trava. Constância ganha de intensidade.
- **Teimosia produtiva** — se algo não funciona, eu não largo até entender o porquê. Foi assim com a Cdriv.
- **Curiosidade técnica** — antes de usar uma lib, eu quero saber o que ela faz por baixo dos panos.

---

## Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=py,go,flask,linux,bash,discord,git,vscode&theme=dark&perline=8" />

<br/><br/>

![Python](https://img.shields.io/badge/Python-111111?style=for-the-badge&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-111111?style=for-the-badge&logo=go&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-111111?style=for-the-badge&logo=flask&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-111111?style=for-the-badge&logo=linux&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-111111?style=for-the-badge&logo=gnubash&logoColor=white)
![SSH](https://img.shields.io/badge/SSH-111111?style=for-the-badge&logo=openssh&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-111111?style=for-the-badge&logo=fastapi&logoColor=white)
![Git](https://img.shields.io/badge/Git-111111?style=for-the-badge&logo=git&logoColor=white)

</div>

- **Python** — minha linguagem principal: automação, bots, ferramentas de segurança e backend com Flask.
- **Go** — uso quando quero binário rápido e leve, principalmente em serviços e ferramentas de linha de comando.
- **Linux / Bash / SSH** — meu ambiente do dia a dia, do Termux no celular ao servidor que eu administro.
- **APIs e protocolos** — REST, WebSocket e o hábito de inspecionar request e payload antes de confiar em qualquer integração.

---

## Projeto em destaque

### [Cdriv](https://github.com/Draken119/cdriv)

[![PyPI](https://img.shields.io/pypi/v/cdriv?style=for-the-badge&color=111111&labelColor=1a1a1a&logo=pypi&logoColor=aaaaaa)](https://pypi.org/project/cdriv/1.0.2/)
[![Python](https://img.shields.io/badge/Python-3.x-111111?style=for-the-badge&logo=python&logoColor=aaaaaa)](https://github.com/Draken119/cdriv)

Biblioteca em Python para controlar o Chromium via ChromeDriver **direto no Termux**, no Android. Ela existe por um motivo simples: Playwright e Selenium não funcionam direito em Android/aarch64, e eu precisava automatizar navegador no celular. Então eu escrevi a alternativa.

```bash
pip install cdriv
```

```python
from cdriv import CDriv

with CDriv() as driver:
    driver.new_session()
    # seu código de automação aqui
```

Publicada no PyPI, documentada e feita a partir de um problema real que eu tinha — não de um tutorial.

### Outras frentes

- **Discord Bot System** — sistema de tickets com slash commands, transcrições, logging e controle de roles, pensado pra escalar sem virar bagunça.
- **Gateway Research** — estudo do WebSocket da Discord Gateway API na unha: opcodes, heartbeat, payload de IDENTIFY e presença, sem lib escondendo o protocolo.
- **API Analyzer** — ferramentas próprias pra inspecionar endpoints, requests e payloads antes de integrar qualquer coisa.
- **Web Control Panels** — painéis em Flask pra gerenciar bots, servidores e processos pelo navegador.
- **Server Automation** — scripts em Bash e SSH pra deploy, monitoramento e controle de processos.
- **[DIO-Cybersec](https://github.com/Draken119/DIO-Cybersec)** — meus labs e estudos de cibersegurança, sempre em ambiente controlado.

---

## GitHub em números

<div align="center">

<img width="49%" src="https://github-stats-extended.vercel.app/api/?username=Draken119&show_icons=true&theme=transparent&hide_border=true&title_color=aaaaaa&text_color=999999&icon_color=cccccc&bg_color=0d0d0d&include_all_commits=true&count_private=true&custom_title=Estat%C3%ADsticas"/>
<img width="49%" src="https://streak-stats.demolab.com?user=Draken119&theme=transparent&hide_border=true&stroke=2a2a2a&ring=aaaaaa&fire=cccccc&currStreakLabel=aaaaaa&sideLabels=777777&currStreakNum=ffffff&sideNums=aaaaaa&dates=666666&background=0d0d0d"/>

<br/><br/>

<img width="49%" src="https://github-stats-extended.vercel.app/api/top-langs/?username=Draken119&layout=compact&theme=transparent&hide_border=true&title_color=aaaaaa&text_color=999999&bg_color=0d0d0d&langs_count=6&custom_title=Linguagens+mais+usadas"/>
<img width="49%" src="https://github-trophies.vercel.app/?username=Draken119&theme=darkhub&no-frame=true&column=3&margin-w=4&margin-h=4&no-bg=true"/>

<br/><br/>

<img src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=Draken119&bg_color=0d0d0d&color=aaaaaa&line=555555&point=cccccc&area=true&area_color=222222&hide_border=true&custom_title=Atividade+de+contribui%C3%A7%C3%A3o" width="98%"/>

</div>

---

<div align="center">

[<img src="https://img.shields.io/badge/now_playing-1DB954?style=for-the-badge&logo=spotify&logoColor=000000&labelColor=1DB954"/>](https://open.spotify.com/track/1hSZY1weCZKmu8uTkF0BwQ?si=JHOG2qUBQp-BCAAY2S4qrA)

<br/>

`alive but not living — trustme` &nbsp; ◁ &nbsp; ❚❚ &nbsp; ▷

<br/><br/>

<sub>Se a ferramenta não existe, eu faço. — Aya</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a1a,55:111111,100:000000&height=90&section=footer&animation=fadeIn" width="100%"/>

</div>
