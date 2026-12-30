# Check-inMI

Sistema de check-in para ministérios infantis: os pais registram a chegada pelo celular, a etiqueta sai na impressora e só um responsável autorizado retira a criança.

**Situação:** em fase de testes em uma igreja. O código é privado porque o produto será oferecido a outras igrejas. Posso apresentá-lo em entrevista.

<p>
  <img src="img/check-inmi-pais.png" alt="Tela inicial do app dos pais" width="250">
  <img src="img/check-inmi-agendar.png" alt="Agendamento com vagas restantes por sala" width="250">
  <img src="img/check-inmi-sala.png" alt="Sala vista pela equipe" width="220">
</p>

*Telas reais, com igreja, logo e nomes fictícios.*

## O problema

Até 140 crianças em um domingo, com dois voluntários por culto na recepção. O sistema precisava deixar a família fazer quase tudo sozinha, sem abrir mão da segurança na saída.

## O que ele faz

- **App dos pais**, no navegador: cadastro, agendamento, check-in por QR Code e código de saída.
- **App da equipe:** salas, visitantes, saída, relatórios e chamado ao responsável.
- **Gerenciador de impressoras** para Windows: várias impressoras de etiqueta, cada uma com seu QR Code e sua fila.
- **Inclusão:** cuidados da criança visíveis para a equipe e encaminhamento à sala de regulação.

## Decisões técnicas

| Desafio | Solução |
| --- | --- |
| Não há servidor próprio | Toda a autorização está nas **Security Rules** do Firestore, com negação por padrão |
| Duas famílias disputam a última vaga | Contador por sala em **transação**; as regras exigem que agendamento e contador mudem na mesma gravação |
| Pai e mãe cadastram a mesma criança | Documentos de índice garantem unicidade; nomes parecidos com a mesma data de nascimento geram uma pergunta |
| O QR Code do cartaz é fixo | O check-in só vale enquanto o computador da impressora renova uma janela curta de tempo |
| Dados sensíveis de crianças | Fotos fora da etiqueta, acesso só da equipe aprovada e cópia de segurança cifrada com **AES-256-GCM** |

## Testes

- Fluxo completo com **Playwright**: pais, equipe e impressoras ao mesmo tempo, com 42 verificações e 17 tentativas de acesso indevido.
- Testes das regras de acesso para o emulador do Firestore, configurados no **GitHub Actions**.

## Tecnologias

JavaScript, HTML, CSS, Firebase (Authentication, Firestore, Hosting), Electron, Playwright, GitHub Actions.

## Meu papel

Defini os requisitos a partir da rotina do ministério em que atuo, estabeleci as regras de negócio, testei cada versão e tomei as decisões do produto. A programação foi feita com apoio de inteligência artificial (Claude).

---

[Voltar ao perfil](../README.md) · [LinkedIn](https://www.linkedin.com/in/thiago-marinho-95654998/)
