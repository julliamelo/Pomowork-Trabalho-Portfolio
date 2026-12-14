# PomoWork · Pausas para prevenir o burnout

Um personagem no canto da tela que ajuda a **prevenir o burnout e a ansiedade no trabalho**: lembra as pausas, a água e a hora de parar, com bom humor.

É um apoio no dia a dia e não substitui acompanhamento profissional.

> **Repositório de portfólio.** Mostra o que o projeto faz. O código-fonte fica em um repositório privado.

![Robô do PomoWork em quatro momentos: bom dia, pergunta do horário, hora da água e despedida](imagens/telas.png)

## O que ele faz

Ao longo do dia, o personagem faz companhia e lembra, com carinho, de cuidar de si:

- ☀️ Dá bom dia e pergunta até que horas você vai
- 💧 Lembra de beber água
- ☕ Chama para o cafezinho
- 🙆 Convida a levantar, espreguiçar e esticar o corpo
- 💬 Puxa uma conversa com o time
- 🚻 Lembra da pausa para o banheiro
- 🍽️ Recebe você na volta do almoço
- 👋 Avisa quando é hora de ir embora

Tudo isso respeitando o seu trabalho: se o microfone ou a câmera estiverem em uso, o aviso espera. Dá para adiar quando não for um bom momento, e a janela não atrapalha quem está digitando.

Há também um histórico das pausas, que só a própria pessoa vê e pode apagar quando quiser.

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
