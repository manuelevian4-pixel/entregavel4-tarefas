# ✅ Gerenciador de Tarefas da Manu – Lifting State Up e useEffect

Oi! Eu sou a Manu e esse é o meu Entregável 4 de Desenvolvimento de Interfaces Dinâmicas e Reativas.

Fiz um gerenciador de tarefas em React (com Vite e Tailwind) onde vários componentes conversam entre si compartilhando o mesmo estado. E ainda tem um cronômetro mostrando há quanto tempo a página está aberta ⏱️

## ▶️ Como rodar
npm install
npm run dev

## 🧩 O que tem no projeto

**Parte 1 – Elevando o estado (Lifting State Up)**
Fiz um exemplo simples com dois componentes irmãos: o `CampoNome`, onde a pessoa digita, e a `Saudacao`, que mostra "Olá, fulano!". Como os dois precisam do mesmo dado, tirei o estado de dentro do filho e subi pro pai (`App`). Agora o `App` guarda o nome e passa pros dois via props. Quando digito no campo, a saudação muda na hora.

**Parte 2 – Gerenciador de Tarefas**
- O **`App`** (pai) guarda a lista de tarefas no estado
- O **`Formulario`** (filho 1) recebe a função `onAdicionar` via props e chama ela quando adiciono uma tarefa
- A **`Lista`** (filho 2) recebe o array de tarefas e mostra na tela, com opção de marcar como concluída e remover
- Usei o **`useEffect`** pra atualizar o **título da aba do navegador** com o número de tarefas pendentes (ex: "3 tarefas pendentes"). Dá pra ver mudando lá em cima na aba!

**Parte 3 – Cronômetro**
Criei o componente `Cronometro`, que usa um `useEffect` com `setInterval` pra contar quanto tempo a página está aberta. No `return` do efeito coloquei o `clearInterval`, que é o **cleanup**: ele desliga o timer quando o componente sai da tela, pra não ficar rodando escondido e gastando memória.

## 💭 Parte 4 – Reflexão

**O que acontece se omitirmos o array de dependências do `useEffect`?**

O array de dependências é o que diz pro React **quando** o efeito deve rodar:
- **Sem array:** o efeito roda **depois de toda renderização**. No meu título da aba isso nem quebraria nada, só ficaria rodando à toa. Mas no cronômetro seria um desastre: a cada segundo o estado muda, o componente renderiza de novo e um **timer novo é criado**. Os timers vão se acumulando e o contador começa a pular números, além de pesar o navegador.
- **Com array vazio `[]`:** roda **uma vez só**, quando o componente aparece. Foi o que usei no cronômetro.
- **Com dependências `[pendentes]`:** roda só **quando aquele valor muda**. Foi o que usei no título da aba.

Ou seja, esquecer o array pode causar efeitos repetidos, vazamento de memória e até loops infinit