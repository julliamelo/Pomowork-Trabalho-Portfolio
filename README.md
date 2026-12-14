# PomoWork · Pausas para prevenir o burnout

Um personagem no canto da tela que ajuda a **prevenir o burnout e a ansiedade no trabalho**: lembra as pausas, a água e a hora de parar, com bom humor.

É um apoio no dia a dia e não substitui acompanhamento profissional.

> **Repositório de portfólio.** Mostra o que o projeto faz. O código-fonte fica em um repositório privado.

![Robô do PomoWork em quatro momentos: bom dia, pergunta do horário, hora da água e despedida](imagens/telas.png)

## O que ele faz

**Pausas ao longo do dia**

- 💧 Água a cada 40 minutos.
- ☕ Cafezinho ou levantar para esticar o corpo, um de cada vez, a cada 1 hora.
- 💬 Troca de ideia com os colegas, às 10:00 e às 15:15.
- 🚻 Banheiro a cada 2 horas.
- Se a água cair muito perto do cafezinho ou de levantar, ela é pulada, para não juntar aviso demais.

**Começo e fim do expediente**

- Dá bom dia pelo nome, pergunta até que horas a pessoa vai e chama na volta do almoço.
- Avisa quando o horário está chegando e se despede.
- Depois do horário, lembra de encerrar a cada 30 minutos, com **Estou saindo** ou **Vou até mais tarde**.

**Respeito ao trabalho**

- Com microfone ou câmera em uso, os avisos esperam.
- Tela bloqueada ou computador parado contam como pausa.
- Cada aviso pode ser adiado por 5 minutos.
- Modo reunião silencia por 1 hora.
- A janela não rouba o foco do teclado, e um clique no personagem tira ele da frente.

**Meu histórico**

- A própria pessoa vê entrada, saída, pausas e tempo parado dos últimos 30 dias e pode apagar quando quiser. Não é registro de ponto.

**Visual**

- Personagem com movimento, que muda conforme o momento.
- A fala aparece em um cartão ao lado, depois que o personagem chega.
- As frases e os botões variam, para não repetir sempre o mesmo aviso.

Os horários, o tamanho do desenho e o nome são ajustados em **Configurações**. O app pode abrir junto com o Windows.

## Seu próprio personagem

O robô é o desenho padrão, mas dá para trocar por um personagem feito para a pessoa. Este é o meu:

![Personagem da autora em quatro momentos: bom dia, pergunta do horário, hora da água e levantar](imagens/personagem.png)

## Privacidade

- Sem vigiar ninguém: o histórico fica só no computador da pessoa.
- O app não ouve, não vê e não anota o que a pessoa está fazendo; guarda só horários de uso.
- Nenhum dado é enviado pela internet.

## Tecnologias

| Tecnologia | Para que é usada |
|---|---|
| **Python** | Linguagem do projeto |
| **PySide6 (Qt)** | Janela do personagem, cartão de fala, animação e ícone perto do relógio |
| **ctypes e winreg** | Conversa com o Windows: tela bloqueada, microfone ou câmera em uso e início automático |
| **rembg** | Tira o fundo dos desenhos (na preparação das imagens) |
| **Pillow e NumPy** | Criam os quadros do movimento (na preparação das imagens) |
| **pytest** | Testes automatizados |
| **PyInstaller** | Gera o programa para Windows |

## Como foi construído

1. Definição da ideia e das regras de pausa.
2. Documento do projeto antes do código.
3. Construção em partes, com testes escritos antes de cada comportamento.
4. Ajustes de visual depois de usar o app.

## Situação

Funcionando no Windows, com **344 testes automatizados**, em fase de uso e melhorias.

## Quer conhecer o código?

O acesso é liberado por convite da autora.

---

© 2026 Júllia Melo. Todos os direitos reservados. O texto e as imagens deste repositório não podem ser usados ou copiados sem autorização.
