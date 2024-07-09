## Guia do Usuário para Utilização do Smart Values

### O que é o Smart Values?

O Smart Values é uma funcionalidade que permite a substituição automática de variáveis em textos, usando dados específicos de uma atividade. Isso é útil para personalizar mensagens, e-mails e outros conteúdos sem precisar fazer isso manualmente.

### Como Funciona?

Imagine que você tem uma atividade com várias informações, como o nome do cliente, a data da atividade, etc. Com o Smart Values, você pode criar templates de texto que serão automaticamente preenchidos com esses dados. 

### Exemplos de Uso

#### 1. Template Simples

Você pode criar um template de texto com variáveis que serão substituídas. Por exemplo:
```text
Olá, ${{cliente.nome}}! Sua atividade está agendada para ${{atividade.data}}.
```

Se você tiver uma atividade com o nome do cliente como "João" e a data da atividade como "10 de julho", o texto será automaticamente convertido para:
```text
Olá, João! Sua atividade está agendada para 10 de julho.
```

#### 2. Listas e Arrays

O Smart Values também lida com listas e arrays. Por exemplo:
```text
Itens na atividade: ${{atividade.itens.#nome}}.
```

Se a atividade tiver itens com os nomes "Item1", "Item2" e "Item3", o texto será convertido para:
```text
Itens na atividade: Item1, Item2, Item3.
```

### Como Usar

1. **Identifique as variáveis que você quer substituir**: Estas variáveis devem estar dentro de `${{}}`.
2. **Crie seu template de texto**: Use as variáveis dentro do template. Por exemplo: `Olá, ${{cliente.nome}}!`
3. **Utilize a função Smart Values para fazer a substituição**: A função cuidará de substituir as variáveis pelos valores corretos da atividade.

### Dicas Úteis

- **Verifique os nomes das variáveis**: As variáveis devem corresponder exatamente aos nomes dos dados na atividade.
- **Use sempre `${{}}`**: Isso ajuda a identificar claramente as variáveis que devem ser substituídas.
- **Arrays e Listas**: Use `#` para indicar que está lidando com listas ou arrays. Por exemplo, `${{atividade.itens.#nome}}`.

### Perguntas Frequentes

**P: O que acontece se a variável não existir?**  
R: Se a variável não for encontrada, será substituída por um hífen `-`.

**P: Posso usar múltiplas variáveis em um único texto?**  
R: Sim! Você pode usar quantas variáveis precisar dentro do seu template.

### Conclusão

O Smart Values é uma ferramenta poderosa para personalizar seus textos de forma dinâmica e automática, economizando tempo e esforço. Com apenas alguns passos simples, você pode criar mensagens personalizadas para cada atividade. Experimente e veja como pode facilitar sua comunicação!