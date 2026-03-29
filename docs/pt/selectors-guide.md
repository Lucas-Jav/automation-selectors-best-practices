# Guia de Seletores para Automações

## Autor
Lucas Oliveira

---

## Objetivo

Este documento define boas práticas para criação de seletores em automações, com foco em **manutenibilidade**, **resiliência** e **clareza**.

Princípio central:

> Um seletor não deve apenas funcionar hoje. Ele deve continuar funcionando quando o DOM mudar minimamente.

---

## Princípios Gerais

### 1. Prefira atributos estáveis e semânticos
Prefira:
- `id`
- `name`
- `data-testid`
- `data-*`
- `aria-label`
- `role`
- texto visível estável

Evite depender de:
- classes dinâmicas
- estrutura profunda do DOM
- índices frágeis
- caminhos absolutos

### 2. O melhor seletor é específico sem ser frágil
Um bom seletor:
- encontra exatamente um elemento
- depende do mínimo possível da estrutura
- deixa clara a intenção

### 3. Não use XPath se existir alternativa melhor
Use XPath principalmente quando precisar de relações estruturais:
- subir no DOM
- encontrar ancestor
- navegar entre irmãos
- localizar com base em contexto

---

## Ordem de Prioridade

1. Atributos estáveis (`data-*`, `id`, `name`)
2. Acessibilidade (`role`, `aria-label`, texto)
3. CSS simples
4. XPath relativo bem construído
5. XPath complexo como último recurso

---

## O que NÃO fazer

### 1. Evitar XPath absoluto

**Ruim**
```xpath
/html/body/div[2]/div[1]/main/div[3]/form/div[2]/button
```

**Melhor**
```xpath
//form[@id="login-form"]//button[@type="submit"]
```

**Ideal (se possível)**
```css
#login-form button[type="submit"]
```

---

### 2. Evitar classes dinâmicas

**Ruim**
```xpath
//tr[contains(@class, "zzhide479_tr")]
```

---

### 3. Não combinar classes em um único contains

**Ruim**
```xpath
//div[contains(@class, "row type")]
```

**Correto**
```xpath
//div[contains(@class, "row") and contains(@class, "type")]
```

---

### 4. Evitar seleção por índice

**Ruim**
```xpath
(//button[contains(text(), "Continue")])[1]
```

---

### 5. Evitar `[1]` quando a intenção importa

Prefira:
```xpath
//tr[position() = 1]
```

---

### 6. Evitar uso excessivo de `//`

**Ruim**
```xpath
//div//button//span
```

**Melhor**
```xpath
//div[@data-testid="actions-container"]/descendant::button/span
```

---

## Boas Práticas

### 1. Usar XPath relativo

```xpath
//form[@id="checkout-form"]/descendant::button[@type="submit"]
```

---

### 2. Preferir `descendant::` em vez de `//`

**Menos explícito**
```xpath
//div[@id="container"]//button
```

**Melhor**
```xpath
//div[@id="container"]/descendant::button
```

---

### 3. Usar `parent::`

```xpath
//span[normalize-space()="Continue"]/parent::button
```

---

### 4. Usar `ancestor::`

```xpath
//input[@name="username"]/ancestor::form
```

---

### 5. Usar irmãos (siblings)

```xpath
//label[normalize-space()="Password"]/following-sibling::input
```

```xpath
//td[normalize-space()="Order Status"]/following-sibling::td
```

---

### 6. Usar `following::` e `preceding::` com cuidado

```xpath
//h2[normalize-space()="Shipping"]/following::button[@type="submit"][position() = 1]
```

---

### 7. Usar `self::` quando necessário

```xpath
//node()[self::button or self::a][contains(normalize-space(), "Continue")]
```

---

### 8. Usar `contains()` corretamente

```xpath
//button[contains(normalize-space(), "Continue")]
```

---

### 9. Sempre usar `normalize-space()` para texto

```xpath
//button[normalize-space()="Continue"]
```

---

### 10. Filtrar por contexto antes de usar posição

**Ruim**
```xpath
(//input)[3]
```

**Melhor**
```xpath
//form[@id="login-form"]/descendant::input[@type="password"]
```

---

## Axes mais usados

- `descendant::`
- `child::`
- `parent::`
- `ancestor::`
- `following-sibling::`
- `preceding-sibling::`
- `following::`
- `preceding::`
- `self::`
- `@attribute`

---

## Classes

**Ruim**
```xpath
//div[contains(@class, "modal error")]
```

**Bom**
```xpath
//div[contains(@class, "modal") and contains(@class, "error")]
```

---

## Exemplos práticos

### Botão com texto interno

```xpath
//button[descendant::span[normalize-space()="Continue"]]
```

---

### Input a partir do label

```xpath
//label[normalize-space()="Username"]/following-sibling::input
```

---

### Linha de tabela

```xpath
//tr[descendant::td[normalize-space()="Invoice"]]
```

---

## Regras para PR

Questione quando:
- XPath absoluto
- uso desnecessário de índice
- classes dinâmicas
- excesso de `//`
- ausência de `normalize-space()`

---

## Checklist

- Existe atributo mais estável?
- Está contextualizado?
- Evita estrutura frágil?
- Evita índice?
- É legível?
- Resiste a mudanças pequenas?

---

## Regra Final

> Selecione pelo significado e pela estrutura, não pelo primeiro seletor que funciona.

---

## Convenção do Time

- Preferir seletores semânticos
- Preferir XPath relativo
- Usar `descendant::` para clareza
- Usar axes estruturais (`parent`, `ancestor`, `siblings`)
- Evitar `[1]`, preferir `position()`
- Um `contains()` por classe
- Evitar classes dinâmicas
- Sempre usar contexto funcional

---

## Resumo

Seletores bons não são os menores — são os mais confiáveis.

Seletores ruins geram:
- automações instáveis
- alto custo de manutenção
- falhas em produção

Seletores bons geram:
- estabilidade
- facilidade de manutenção
- escalabilidade

---

**Lucas Oliveira**

