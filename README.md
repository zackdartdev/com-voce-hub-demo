# Grupo Com Você · demonstração

Página em React e TypeScript. [Index.tsx](src/pages/Index.tsx) reúne as áreas de atuação, parcerias e contato. O formulário usa React Hook Form e Zod antes de chamar uma função do Supabase.

## No terminal

Na raiz do repositório, execute os comandos abaixo.

```sh
npm ci
# Compilar antes de iniciar o servidor de desenvolvimento
npm run build
npm run dev
```

## Notas de desenvolvimento

Abra o endereço que o Vite imprimir no terminal. Use Node.js e npm.

Para demonstrar a validação, preencha um endereço de e-mail inválido e confira se o erro aparece antes da requisição. O nome da versão não garante um ambiente isolado. Confirme o projeto Supabase de teste antes de enviar qualquer mensagem.

### Caminho de uma mensagem

1. O formulário valida os campos no navegador.
2. O cliente chama `send-contact-email`. A implementação fica em [supabase/functions](supabase/functions/).
3. Se a chamada falhar, compare o nome dos campos com o contrato da função. Se ela nem aparecer na aba Rede, comece pela validação.

```sh
# Localizar o ponto de integração e verificar o código
git grep -n send-contact-email -- src/components/Contact.tsx
npm run lint
```

O servidor do Vite não inicia a função remota. Use dados fictícios e mantenha credenciais administrativas fora do front-end.
