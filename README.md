# To-Do List

Uma lista de tarefas com visual cyberpunk, feita com React e TypeScript. Dá para criar, editar, concluir, excluir, reordenar, buscar e filtrar tarefas.

## Como rodar

Requer Node.js 20.19 ou mais recente da linha 20, ou 22.12 em diante.

```bash
git clone <repository-url>
cd to-do-list
npm install
npm run dev
```

## Decisões

- **Tarefas salvas no navegador:** elas ficam no `localStorage`, então não há conta nem servidor. Em troca, não aparecem em outros dispositivos e somem se os dados do site forem apagados.
- **Ordem separada das tarefas:** a posição de cada tarefa fica em uma lista própria de IDs. Reordenar não altera as tarefas em si.
- **Componentes próprios:** botões, campos e modais são do projeto, sem biblioteca de interface.
- **Ícones pela internet:** o Iconify os baixa na primeira vez. Sem conexão, a lista funciona, mas os ícones podem não aparecer.

## Licença

[MIT](LICENSE)
