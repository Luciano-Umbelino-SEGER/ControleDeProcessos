# SIGEMP – Guia de Padrões Visuais

Guia de consulta para quem cria ou altera telas do SIGEMP. Ele descreve onde fica cada estilo, quais classes usar e como montar as telas de listagem e de detalhe.

| | |
|---|---|
| **Versão** | 1.0 – 16/12/2026 |
| **Origem** | Centralização do CSS (Entrega B), branch `refactor/css-organization` |
| **Base** | Código após o commit `81fac07` |
| **Referências** | `SIGEMP – Documento de Contexto` e `docs/MENU_SIGEMP.md` |

**Convenções deste guia:**

- ✅ **Padrão implementado:** o que o sistema já faz e deve ser mantido.
- 💡 **Recomendação para telas novas:** como fazer quando houver mais de uma forma em uso hoje.
- ⚠️ **Atenção:** armadilha conhecida.
- Os caminhos de templates partem de `controleprocessos/arquiteturaprocessos/templates/`, salvo indicação. Os de CSS partem de `controleprocessos/static/css/`.

---

<a id="sumario"></a>
## Sumário

1. [Para que serve este guia](#s1)
2. [Como o CSS está organizado](#s2)
   1. [Arquivos e responsabilidades](#s2-1)
   2. [Ordem de carregamento](#s2-2)
   3. [Onde colocar um estilo novo](#s2-3)
   4. [Cuidados com o Bootstrap e o Tailwind](#s2-4)
3. [Estrutura comum das páginas](#s3)
   1. [Herança de base.html e blocos disponíveis](#s3-1)
   2. [Classes de página (classe_body)](#s3-2)
4. [Padrão de listagem](#s4)
   1. [Anatomia da tela](#s4-1)
   2. [Título e contador](#s4-2)
   3. [Barra de filtros](#s4-3)
   4. [Botões da barra: Filtrar, Limpar e + Novo](#s4-4)
   5. [Exportação](#s4-5)
   6. [Tabela: cabeçalho, células e zebrado](#s4-6)
   7. [Realce da linha (realce-linhas)](#s4-7)
   8. [Coluna de ações](#s4-8)
   9. [Linha vazia e paginação](#s4-9)
   10. [Casos especiais: Arquitetura de Processos e Processos](#s4-10)
5. [Padrão de detalhe](#s5)
   1. [Anatomia da tela](#s5-1)
   2. [Contêiner e título](#s5-2)
   3. [Os quatro modos: incluir, visualizar, editar e excluir](#s5-3)
   4. [Campos, rótulos e contador de caracteres](#s5-4)
   5. [Campos somente leitura e herdados](#s5-5)
   6. [Select2](#s5-6)
   7. [Mensagens de validação](#s5-7)
   8. [Botões de ação e Voltar/Cancelar](#s5-8)
   9. [Confirmação de exclusão](#s5-9)
6. [Componentes compartilhados](#s6)
7. [Painéis estatísticos](#s7)
8. [Portal SEGER](#s8)
9. [Variações conhecidas (estado atual)](#s9)
10. [Checklist para uma tela nova](#s10)

---

<a id="s1"></a>
## 1. Para que serve este guia

O SIGEMP tem dois padrões principais de tela: **listagem** e **detalhe**. Este guia registra como eles estão implementados, para que telas novas e alterações sigam o mesmo caminho.

Princípios:

- **Preservar o que funciona.** O guia descreve padrões existentes; não cria padrões novos.
- **Simplicidade.** O SIGEMP não é um projeto de engenharia de CSS: Tailwind no template sempre que possível e CSS próprio só quando uma regra se repete ou o Tailwind não resolve.
- **Variações não são corrigidas por este guia.** As diferenças entre telas estão listadas na [seção 9](#s9) e só serão tratadas em demanda própria, com aval da equipe.

**Quando atualizar:** quando um padrão mudar de verdade, por exemplo uma classe nova compartilhada, um componente novo ou uma decisão de layout. Não é diário de tarefas.

[↑ Voltar ao sumário](#sumario)

---

<a id="s2"></a>
## 2. Como o CSS está organizado

<a id="s2-1"></a>
### 2.1 Arquivos e responsabilidades

✅ Desde a Entrega A, o CSS do SIGEMP fica em 5 arquivos, um por padrão de tela:

| Arquivo | Conteúdo | Onde é carregado |
|---|---|---|
| `base.css` | `[x-cloak]` e menu lateral | Todas as telas internas que herdam de `base.html` |
| `listagem.css` | Barra de filtros (`filtro-*`), `table-listagem`, `realce-linhas` e regras da Arquitetura de Processos (`zebra-safe`, pastas, `objetivo-truncate`) | Todas as telas internas que herdam de `base.html` |
| `formulario.css` | `campo-herdado`, tema do Select2, regras com escopo de `#form-processomapear` e `#form-usuario` | Todas as telas internas que herdam de `base.html` |
| `estatisticas.css` | Gráficos e regras dos painéis | Só nas 4 telas de estatística (`{% block head %}`) |
| `portal.css` | Animação de entrada dos cartões | Só no Portal (`base_portal.html`) |

⚠️ Não há blocos `<style>` nos templates ativos. Todo CSS próprio fica nesses arquivos.

<a id="s2-2"></a>
### 2.2 Ordem de carregamento

Definida em `base.html`:

```
Bootstrap → Font Awesome → Select2 → base.css → listagem.css → formulario.css → (bloco head) → Tailwind
```

- O **Tailwind** (Play CDN) gera o CSS no navegador e o injeta **no fim do `<head>`**. Por isso, ele vem depois de todos os `<link>`, embora o `<script>` apareça antes.
- O CSS do SIGEMP precisa vir **depois do Select2**, para que o tema próprio do Select2 vença o padrão da biblioteca.

<a id="s2-3"></a>
### 2.3 Onde colocar um estilo novo

💡 Nesta ordem de preferência:

1. **Classe Tailwind no próprio template.** É o caso mais comum.
2. **Regra que se repete entre telas do mesmo padrão:** no arquivo do padrão (`listagem.css` ou `formulario.css`).
3. **Regra específica de uma tela:** no arquivo do padrão, com escopo `:where(#id-do-form)`. Exemplo real de `formulario.css`:

   ```css
   :where(#form-usuario.username-editavel) #id_username[disabled] { ... }
   ```

   O `:where()` restringe a regra ao formulário **sem somar especificidade**, então a regra se comporta como se estivesse no próprio template.
4. **Nunca** um bloco `<style>` no template nem um arquivo CSS novo para uma tela só.

<a id="s2-4"></a>
### 2.4 Cuidados com o Bootstrap e o Tailwind

⚠️ O Bootstrap 5.1.3 (só o CSS) convive com o Tailwind. Várias utilitárias do Bootstrap têm **o mesmo nome** das do Tailwind e usam `!important`, então vencem:

| Classe | Efeito do Bootstrap | Consequência |
|---|---|---|
| `bg-white` | `background-color: #fff !important` | Anula `hover:bg-*` no mesmo elemento. Foi a causa do realce que só funcionava nas linhas azuis (ver [4.7](#s4-7)) |
| `border` | Força a cor `#dee2e6` | `border-gray-200` e similares podem não ter efeito |
| `shadow` | Sombra fixa com `!important` | Anula `hover:shadow-md` |

Também o *Reboot* do Bootstrap aplica `a:hover { color: #0A58CA }` aos links, o que afeta links sem cor de hover própria.

💡 Quando um efeito do Tailwind não aparecer, verifique primeiro se há uma classe do Bootstrap com o mesmo nome. Um `!important` próprio só se justifica para vencer outro `!important`, como em `realce-linhas`, e deve ter um comentário explicando o motivo.

A retirada do Bootstrap está prevista para depois da integração com o Acesso Cidadão.

[↑ Voltar ao sumário](#sumario)

---

<a id="s3"></a>
## 3. Estrutura comum das páginas

<a id="s3-1"></a>
### 3.1 Herança de base.html e blocos disponíveis

✅ Toda tela interna herda de `base.html`, que já inclui navbar, menu lateral, mensagens (`flash_messages`), modal de confirmação, rodapé e os CSS do SIGEMP.

| Bloco | Uso |
|---|---|
| `titulo` | Título da aba do navegador |
| `head` | CSS ou scripts extras da tela (ex.: `estatisticas.css`) |
| `classe_body` | Classe extra no `<body>` (ver [3.2](#s3-2)) |
| `body` | Conteúdo da tela, renderizado dentro do `<main>` |

```django
{% extends 'base.html' %}
{% load static %}

{% block titulo %}Classificações{% endblock %}

{% block body %}
  ...
{% endblock %}
```

<a id="s3-2"></a>
### 3.2 Classes de página (classe_body)

✅ Quando uma regra precisa valer **para a tela inteira**, a tela marca o `<body>` com uma classe e a regra fica restrita a ela com `:where()`. Exemplo real de `estatisticas/dashboard.html`:

```django
{% block head %}
<link rel="stylesheet" href="{% static 'css/estatisticas.css' %}">
{% endblock %}

{% block classe_body %} painel-estatistico{% endblock %}
```

E em `estatisticas.css`:

```css
:where(.painel-estatistico) canvas:hover { ... }
```

⚠️ O espaço antes de `painel-estatistico` é necessário, porque o bloco é concatenado às classes existentes do `<body>`.

[↑ Voltar ao sumário](#sumario)

---

<a id="s4"></a>
## 4. Padrão de listagem

**Referências:** `processos/processos.html` (listagem completa, com filtros) e `estrutura/classificacoes.html` (listagem simples).

<a id="s4-1"></a>
### 4.1 Anatomia da tela

```
┌──────────────────────────────────────────────────────────┐
│ Título (contador)                                         │
│ ┌ Barra de filtros ─────────────────────────────────────┐ │
│ │ campos ...                    [Filtrar] [Limpar] [+ Novo] │
│ └───────────────────────────────────────────────────────┘ │
│                                               Exportar ▾  │
│ ┌ Tabela ───────────────────────────────────────────────┐ │
│ │ cabeçalho azul                                  Ações │ │
│ │ linha branca                                  👁 ✎ 🗑 │ │
│ │ linha azul                                    👁 ✎ 🗑 │ │
│ └───────────────────────────────────────────────────────┘ │
│ Página 1 de N                 « Primeira ‹ Anterior ...   │
└──────────────────────────────────────────────────────────┘
```

<a id="s4-2"></a>
### 4.2 Título e contador

✅ `h2` azul com o total entre parênteses. De `processos/processos.html`:

```django
<h2 class="text-2xl font-bold text-blue-800 mb-6">
  Processos
  <span class="text-base font-normal text-gray-600">
      ({{ total_registros }} processo{{ total_registros|pluralize:"s" }})
  </span>
</h2>
```

<a id="s4-3"></a>
### 4.3 Barra de filtros

✅ As classes `filtro-*` ficam em `listagem.css`. De `processos/processos.html`:

```django
<form method="GET" class="mb-0.5">
  <div class="filtro-container filtro-compacto">
    <div class="filtro-wrapper">

      <div class="filtro-grupo">
        <div class="filtro-campo">
          <label class="filtro-label">Processo</label>
          <input type="text" name="nome" value="{{ request.GET.nome }}"
                 placeholder="Digite Processo/Subprocesso..."
                 class="filtro-input w-[170px]">
        </div>
        ...
      </div>

      <div class="filtro-acoes"> ... </div>

    </div>
  </div>
</form>
```

| Classe | Papel |
|---|---|
| `filtro-container` | Caixa azul-clara com borda |
| `filtro-compacto` | Variante com campos mais baixos (29 px) |
| `filtro-wrapper` | Linha única: campos à esquerda, botões à direita |
| `filtro-grupo` | Agrupa os campos, sem quebrar a linha (rola na horizontal se faltar espaço) |
| `filtro-campo` | Rótulo + campo, em coluna |
| `filtro-label` | Rótulo azul, 12 px |
| `filtro-input`, `filtro-select` | Campos de 32 px (29 px no modo compacto), com foco azul |

A largura de cada campo é definida com Tailwind no próprio elemento (ex.: `w-[170px]`).

💡 Use essas classes em listagens novas com filtro. Hoje elas aparecem em 3 telas (Processos, Processos a Mapear e Áreas Responsáveis); as demais montam a barra com Tailwind direto (ver [seção 9](#s9)).

<a id="s4-4"></a>
### 4.4 Botões da barra: Filtrar, Limpar e + Novo

✅ De `processos/processos.html`:

```django
<div class="filtro-acoes">
  <button type="submit" class="filtro-botao filtro-botao-primario">Filtrar</button>
  <a href="{% url 'arquiteturaprocessos:processos' %}"
     class="filtro-botao filtro-botao-secundario">Limpar</a>
  {% if pode_cadastrar %}
    <a href="{% url 'arquiteturaprocessos:criar_processo' %}"
       class="filtro-botao filtro-botao-primario">+ Novo</a>
  {% endif %}
</div>
```

- **Primário (azul):** `filtro-botao filtro-botao-primario`.
- **Secundário (cinza):** `filtro-botao filtro-botao-secundario`.
- O botão **+ Novo** só aparece com a permissão (`pode_cadastrar`).

<a id="s4-5"></a>
### 4.5 Exportação

✅ Componente compartilhado, alinhado à direita entre os filtros e a tabela:

```django
<div class="flex justify-end mb-0.5">
    {% include 'components/exportacao/export_dropdown.html' with exportacao_habilitada=True export_resource='processos' %}
</div>
```

⚠️ `export_resource` precisa corresponder a um recurso tratado pela exportação no backend. O componente só cuida da parte visual.

<a id="s4-6"></a>
### 4.6 Tabela: cabeçalho, células e zebrado

✅ Estrutura comum:

```django
<div class="overflow-x-auto">
  <table class="realce-linhas table-listagem w-full bg-white border border-gray-200 rounded-lg shadow">
    <thead class="bg-blue-100 text-blue-800">
      <tr>
        <th class="py-3 px-4 text-left">Descrição</th>
        ...
        <th class="py-3 px-4 text-center">Ações</th>
      </tr>
    </thead>
    <tbody>
      {% for item in itens %}
      <tr class="text-blue-500 {% cycle 'bg-white' 'bg-blue-50' %}">
        ...
      </tr>
      {% endfor %}
    </tbody>
  </table>
</div>
```

*(Baseado em `estrutura/classificacoes.html`.)*

**Cabeçalho:** `bg-blue-100 text-blue-800`. **Texto das linhas:** `text-blue-500`.

**`table-listagem`** (em `listagem.css`) padroniza a fonte (13 px), o espaçamento vertical das células, o respiro lateral da primeira e da última coluna e centraliza o título da coluna Ações.

💡 Use `table-listagem` em listagens novas. Hoje ela está em 6 das 14 listagens; nas outras, o espaçamento é definido célula a célula com Tailwind (ver [seção 9](#s9)).

**Zebrado:** linhas alternadas `bg-white` / `bg-blue-50`, de duas formas equivalentes:

| Forma | Exemplo | Quando usar |
|---|---|---|
| `{% cycle %}` | `{% cycle 'bg-white' 'bg-blue-50' %}` | 💡 Preferida: listagens simples, uma linha por registro |
| `divisibleby` | `{% if forloop.counter\|divisibleby:2 %}bg-blue-50{% else %}bg-white{% endif %}` | Quando o contador precisa controlar outras linhas (ex.: subprocessos em Processos) |

<a id="s4-7"></a>
### 4.7 Realce da linha (realce-linhas)

✅ **Padrão obrigatório de todas as listagens** (decisão de 15/12/2026). Ao passar o mouse, **qualquer** linha, branca ou azul, fica azul `#dbeafe` (`blue-100` do Tailwind).

**Como usar:** acrescente `realce-linhas` ao `<table>`.

```html
<table class="realce-linhas table-listagem w-full bg-white border border-gray-200 rounded-lg shadow">
```

A regra, em `listagem.css`:

```css
.realce-linhas tbody tr:hover {
  background-color: #dbeafe !important; /* blue-100 */
  transition: background-color 150ms;
}
```

**Por que `!important`:** as linhas brancas usam `bg-white`, que o Bootstrap define com `!important` (ver [2.4](#s2-4)). Só outro `!important`, mais específico, vence. Era por isso que, antes da padronização, `hover:bg-blue-100` só funcionava nas linhas azuis.

💡 Em telas novas, **não** use `hover:bg-blue-100` nas linhas: é redundante. As telas antigas ainda têm essa classe, mantida por decisão da equipe, sem efeito prático.

A linha "Nenhum registro encontrado" também realça. Isso foi decidido de propósito, para manter a regra simples.

<a id="s4-8"></a>
### 4.8 Coluna de ações

✅ Última coluna, com ícones SVG alinhados e condicionados às permissões. De `processos/processos.html` (SVGs resumidos):

```django
<td class="py-3 px-2 text-center">
  <div class="flex justify-center items-center space-x-1.5">
    {% if pode_visualizar %}
      <a href="{% url '...:visualizar_processo' processo.pk %}"
         class="text-blue-600 hover:text-blue-800" title="Visualizar"> <svg .../> </a>
    {% endif %}
    {% if pode_editar %}
      <a href="{% url '...:editar_processo' processo.pk %}"
         class="text-yellow-600 hover:text-yellow-800" title="Editar"> <svg .../> </a>
    {% endif %}
    {% if pode_excluir %}
      <a href="{% url '...:excluir_processo' processo.pk %}"
         class="text-red-600 hover:text-red-800" title="Excluir"> <svg .../> </a>
    {% endif %}
  </div>
</td>
```

| Ação | Cor | Ícone |
|---|---|---|
| Visualizar | `text-blue-600` → `hover:text-blue-800` | Olho |
| Editar | `text-yellow-600` → `hover:text-yellow-800` | Lápis |
| Excluir | `text-red-600` → `hover:text-red-800` | Lixeira |

- Todo ícone tem `title`, que aparece como dica ao passar o mouse.
- Os ícones levam às telas de detalhe nos modos visualizar, editar e excluir (ver [5.3](#s5-3)).
- A exclusão sempre passa pela tela de detalhe em modo exclusão, e não é feita direto da listagem.

<a id="s4-9"></a>
### 4.9 Linha vazia e paginação

✅ **Linha vazia**, com `colspan` igual ao número de colunas:

```django
{% empty %}
  <tr>
    <td colspan="11" class="py-4 px-4 text-center text-gray-500">
      Nenhum processo encontrado.
    </td>
  </tr>
```

✅ **Paginação**, abaixo da tabela. De `processos/processos.html`:

```django
<div class="flex justify-between items-center mt-6 text-sm text-gray-700">
  <div>Página {{ page_obj.number }} de {{ page_obj.paginator.num_pages }}</div>
  {% if page_obj.has_previous or page_obj.has_next %}
    <div class="flex space-x-2">
      {% if page_obj.has_previous %}
        <a href="?page=1&{{ query_string }}" class="px-3 py-1 border rounded hover:bg-blue-100 transition">« Primeira</a>
        <a href="?page={{ page_obj.previous_page_number }}&{{ query_string }}" class="px-3 py-1 border rounded hover:bg-blue-100 transition">‹ Anterior</a>
      {% endif %}
      {% if page_obj.has_next %}
        <a href="?page={{ page_obj.next_page_number }}&{{ query_string }}" class="px-3 py-1 border rounded hover:bg-blue-100 transition">Próxima ›</a>
        <a href="?page={{ page_obj.paginator.num_pages }}&{{ query_string }}" class="px-3 py-1 border rounded hover:bg-blue-100 transition">Última »</a>
      {% endif %}
    </div>
  {% endif %}
</div>
```

O `query_string` preserva os filtros ao mudar de página.

<a id="s4-10"></a>
### 4.10 Casos especiais: Arquitetura de Processos e Processos

**Arquitetura de Processos** (`arquiteturaprocessos/arquiteturaprocessos.html`, página pública):

- ✅ **Zebrado por posição** (`zebra-safe`, em `listagem.css`): usa `nth-child` com cores próprias (`#ffffff` / `#f1f7ff`) e ignora as classes das linhas. Isso garante a alternância contínua entre processos e subprocessos.
- ✅ **Ícones de pasta** dos documentos: `pasta-icon`, `pasta-docs` (cresce no hover e quando aberta) e `pasta-vazia`.
- ✅ **`objetivo-truncate`:** limita o objetivo a 2 linhas, com reticências.
- A tabela também usa `realce-linhas`, e o realce vence o zebrado por vir depois no arquivo.

**Processos** (`processos/processos.html`):

- Os subprocessos ficam em linhas ocultas (`hidden`) até o usuário expandir o processo pai.
- ⚠️ Por isso, **não use** o zebrado por posição (`zebra-safe`/`nth-child`) nessa tela: as linhas ocultas entram na contagem e quebram a alternância. O zebrado é calculado no template, com `divisibleby`.

[↑ Voltar ao sumário](#sumario)

---

<a id="s5"></a>
## 5. Padrão de detalhe

**Referências:** `estrutura/form_classificacao.html` (padrão completo, com o painel de erros oficial) e `estrutura/form_arearesponsavel.html` (somente leitura com `fieldset`). Para formulários complexos: `processos/form_processo.html`.

✅ Uma mesma tela de detalhe atende aos modos aplicáveis (incluir, visualizar, editar e excluir). O template recebe o modo da view e ajusta título, campos e botões.

<a id="s5-1"></a>
### 5.1 Anatomia da tela

```
┌──────────────── contêiner azul-claro, borda azul ───────────────┐
│                  Título conforme o modo                          │
│  ┌ Painel de erros (só quando há erros) ──────────────────────┐  │
│  │ Não foi possível concluir a operação ...                   │  │
│  └────────────────────────────────────────────────────────────┘  │
│  Rótulo                                                          │
│  [ campo .......................................... ]            │
│  ...                                                             │
│                         [Ação principal]  [Voltar/Cancelar]      │
└──────────────────────────────────────────────────────────────────┘
```

<a id="s5-2"></a>
### 5.2 Contêiner e título

✅ De `estrutura/form_arearesponsavel.html`:

```django
<div class="max-w-5xl mx-auto bg-blue-50 border-2 border-blue-800 rounded-lg p-8 shadow-lg">

    <h2 class="text-2xl font-bold text-center mb-8 text-blue-800">
        ...
    </h2>
```

A largura máxima (`max-w-5xl`, `max-w-6xl` etc.) varia conforme o volume de campos da tela.

<a id="s5-3"></a>
### 5.3 Os quatro modos: incluir, visualizar, editar e excluir

✅ O padrão prevê **quatro modos**, mas cada tela implementa **apenas os modos aplicáveis à sua funcionalidade**. Por exemplo, `cadeiavalor/form_imagem_cadeia_valor.html` não tem modo de exclusão.

A view envia ao template as variáveis `modo_visualizacao`, `modo_edicao` e `modo_exclusao`, conforme o modo em uso. Sem nenhuma delas, a tela está em **inclusão**. Algumas views também enviam `modo_inclusao`.

**Título.** De `estrutura/form_tipodocumento.html`:

```django
{% if modo_visualizacao %}
    Visualizar Definição de {{ nome_documento }}
{% elif modo_edicao %}
    Editar Definição de {{ nome_documento }}
{% elif modo_exclusao %}
    Excluir Definição de {{ nome_documento }}
{% else %}
    Incluir Definição de {{ nome_documento }}
{% endif %}
```

**Resumo por modo:**

| Modo | Campos | Botão principal | Botão secundário |
|---|---|---|---|
| Incluir | Editáveis | **Adicionar** (ex.: "Adicionar Classificação") | Cancelar |
| Visualizar | Somente leitura | — | **Voltar** |
| Editar | Editáveis | **Salvar Alterações** | Cancelar |
| Excluir | Somente leitura | **Confirmar Exclusão** (abre o modal) | Cancelar |

O mesmo `{% if %}` costuma aparecer também no bloco `titulo` (aba do navegador).

<a id="s5-4"></a>
### 5.4 Campos, rótulos e contador de caracteres

✅ **Rótulo** azul acima do campo:

```django
<label class="block text-sm font-semibold text-blue-800 mb-1">
    {{ field.label }}
</label>
```

✅ **Contador de caracteres** com Alpine.js para campos longos: cinza, depois amarelo perto do limite e vermelho no limite. De `estrutura/form_tipodocumento.html`:

```django
<div x-data="{ count: 0, max: 3000 }" class="relative">

    {{ field|add_attr:"@input:count = $event.target.value.length"|add_attr:"maxlength:3000" }}

    <div class="text-sm mt-1 text-right"
         x-init="count = $el.previousElementSibling.value.length"
         :class="{
            'text-gray-500': count < 2800,
            'text-yellow-600': count >= 2800 && count < max,
            'text-red-600': count >= max
         }">
        <span x-text="count"></span> / 3000
    </div>

</div>
```

O filtro `add_attr` vem de `{% load form_tags %}`.

<a id="s5-5"></a>
### 5.5 Campos somente leitura e herdados

✅ **Somente leitura (visualizar e excluir):** os campos ficam dentro de um `fieldset` desabilitado. De `estrutura/form_arearesponsavel.html`:

```django
<fieldset {% if modo_visualizacao or modo_exclusao %}disabled{% endif %}>
    ...
</fieldset>
```

*(No original, a condição inclui também `not form.instance.ativo`, que é regra específica dessa tela.)*

⚠️ Campos dentro de um `fieldset disabled` **não são enviados** no POST. Por isso, a exclusão é confirmada pelo modal, que envia o próprio formulário (ver [5.9](#s5-9)).

✅ **Campo herdado (`campo-herdado`, em `formulario.css`):** fundo cinza para campos cujo valor vem do processo pai. A classe é aplicada e removida por JavaScript (`static/js/heranca_processo.js`), inclusive nos campos Select2, e não deve ser escrita à mão no template.

✅ **Regras de tela em `formulario.css`:**

- `:where(#form-processomapear)`: aparência dos campos desabilitados no modo visualização do Processo a Mapear.
- `:where(#form-usuario)`: campos desabilitados do formulário de usuário. O campo **Usuário** aparece como prévia editável na inclusão e na edição, por meio da classe `username-editavel` no `<form>`.

<a id="s5-6"></a>
### 5.6 Select2

✅ Os selects com busca usam Select2. O tema visual do SIGEMP (altura, bordas, foco e destaque dos itens) fica em `formulario.css`, e a inicialização em `static/js/select2-config.js`, carregado por `base.html`.

⚠️ Se o tema do Select2 parecer "voltar ao padrão", confira se a ordem de carregamento de `base.html` foi alterada: o CSS do SIGEMP precisa vir **depois** do CSS do Select2 (ver [2.2](#s2-2)).

<a id="s5-7"></a>
### 5.7 Mensagens de validação

✅ **Padrão oficial** (Documento de Contexto, seção 8):

- As inconsistências aparecem num **painel vermelho no topo** do formulário, com o título *"Não foi possível concluir a operação devido às seguintes inconsistências:"*.
- Cada item segue o formato **Campo:** mensagem.
- **Não há** mensagens repetidas abaixo dos campos.
- O `<form>` usa `novalidate`, para que toda validação ocorra no Django e apareça no painel.

De `estrutura/form_classificacao.html`:

```django
{% if form.errors %}
    <div class="bg-red-100 border border-red-400 text-red-700 px-6 py-4 rounded mb-6">

        <strong class="block mb-2">
            Não foi possível concluir a operação devido às seguintes inconsistências:
        </strong>

        <ul class="list-disc list-inside space-y-1">
            {% for error in form.non_field_errors %}
                <li>{{ error }}</li>
            {% endfor %}

            {% for field in form %}
                {% for error in field.errors %}
                    <li><strong>{{ field.label }}:</strong> {{ error }}</li>
                {% endfor %}
            {% endfor %}
        </ul>
    </div>
{% endif %}

<form method="post" id="form-classificacao" enctype="multipart/form-data" novalidate>
```

Também segue a convenção de ids do Documento de Contexto: `form_<nome>.html` tem `<form id="form-<nome>">`.

⚠️ Algumas telas ainda mostram erros abaixo dos campos ou não usam `novalidate`, como `form_tipodocumento.html` (ver [seção 9](#s9)).

<a id="s5-8"></a>
### 5.8 Botões de ação e Voltar/Cancelar

✅ Alinhados à direita, ao final do formulário. De `estrutura/form_classificacao.html` (resumido):

```django
<div class="flex justify-end mt-8 space-x-4">
    {% if not modo_visualizacao %}
        {% if modo_exclusao %}
            <button type="button" class="bg-blue-600 text-white px-6 py-2 rounded hover:bg-blue-700 transition"
                    @click="$dispatch('abrir-modal-confirmacao', { ... })">
                Confirmar Exclusão
            </button>
        {% elif modo_edicao %}
            <button type="submit" class="bg-blue-600 text-white px-6 py-2 rounded hover:bg-blue-700 transition">
                Salvar Alterações
            </button>
        {% else %}
            <button type="submit" class="bg-blue-600 text-white px-6 py-2 rounded hover:bg-blue-700 transition">
                Adicionar Classificação
            </button>
        {% endif %}
    {% endif %}

    <a href="{% url 'arquiteturaprocessos:classificacoes' %}"
       class="bg-gray-300 text-gray-800 px-6 py-2 rounded hover:bg-gray-400 transition">
        {% if modo_visualizacao %}Voltar{% else %}Cancelar{% endif %}
    </a>
</div>
```

| Botão | Classes |
|---|---|
| Principal | `bg-blue-600 text-white px-6 py-2 rounded hover:bg-blue-700 transition` |
| Secundário | `bg-gray-300 text-gray-800 px-6 py-2 rounded hover:bg-gray-400 transition` |

O botão secundário volta para a listagem: "Voltar" na visualização e "Cancelar" nos demais modos.

<a id="s5-9"></a>
### 5.9 Confirmação de exclusão

✅ **Padrão implementado:** o modal global `components/modal_confirmacao.html`, já incluído em `base.html`. A tela só dispara um evento com a URL e a mensagem. De `estrutura/form_classificacao.html`:

```django
<button type="button"
        class="bg-blue-600 text-white px-6 py-2 rounded hover:bg-blue-700 transition"
        @click="$dispatch('abrir-modal-confirmacao', {
            url: '{% url 'arquiteturaprocessos:excluir_classificacao' classificacao.id %}',
            mensagem: 'Confirma a exclusão da classificação <strong>{{ classificacao.nome }}</strong>?'})">
    Confirmar Exclusão
</button>
```

O modal mostra a mensagem (HTML permitido) e os botões **Sim** e **Não**. **Sim** envia um POST para a `url` informada, com o token CSRF.

⚠️ O parâmetro opcional `salvarAntes` é um fluxo especial do Processo a Mapear (salvar e iniciar). Não use em outras telas.

💡 Em telas novas, use **só** o modal global. Três formulários ainda têm um modal próprio com `abrirModalConfirmacao()` (ver [seção 9](#s9)).

[↑ Voltar ao sumário](#sumario)

---

<a id="s6"></a>
## 6. Componentes compartilhados

| Componente | Caminho | Uso |
|---|---|---|
| Mensagens do sistema | `components/layout/flash_messages.html` | Já incluído em `base.html`. Exibe as mensagens do Django (`messages.success`, `error`, `warning`, `info`) com cor e ícone por tipo, e as remove sozinho após 10 segundos |
| Modal de confirmação | `components/modal_confirmacao.html` | Já incluído em `base.html`. Ver [5.9](#s5-9) |
| Exportação | `components/exportacao/export_dropdown.html` | Botão "Exportar" das listagens. Ver [4.5](#s4-5) |
| Lista de documentos | `components/modal_lista_documentos.html` | Modal com os documentos de um processo (Arquitetura de Processos) |
| Visualizador de documento | `components/modal_documento_processo.html` | Exibe PDFs e links dentro do sistema |
| Menu lateral | `components/layout/sidebar*.html` e `components/layout/menu/menu.html` | Estrutura descrita em `docs/MENU_SIGEMP.md` |
| Perfil do usuário | `components/layout/profile_modal.html` | Modal "Meu Perfil", já incluído em `base.html` |

💡 Antes de criar um modal, mensagem ou botão de exportação, verifique se um destes componentes já resolve.

[↑ Voltar ao sumário](#sumario)

---

<a id="s7"></a>
## 7. Painéis estatísticos

✅ As telas de estatística (`estatisticas/`) carregam `estatisticas.css` pelo bloco `head`. Duas delas, `dashboard.html` e `estatisticaprocessos.html`, também marcam o `<body>` com `painel-estatistico` (exemplo em [3.2](#s3-2)).

| Regra | Efeito |
|---|---|
| `.canvas-compact`, `.canvas-grafico` | Altura dos gráficos |
| `.dashboard-container` | Contêiner do painel |
| `:where(.painel-estatistico) .bg-white` / `.shadow` | Fundo e sombra dos cartões, só nos painéis |
| `:where(.painel-estatistico) canvas:hover` | Zoom do gráfico ao passar o mouse |

⚠️ Essas regras afetam classes genéricas (`bg-white`, `shadow`, `canvas`). Por isso, valem **apenas** nas telas com `painel-estatistico`. Não aplique essa classe a outras telas.

[↑ Voltar ao sumário](#sumario)

---

<a id="s8"></a>
## 8. Portal SEGER

✅ O Portal (`/portal/`) tem layout próprio e **não** herda de `base.html`:

- **Layout:** `portalseger/templates/portalseger/base_portal.html`.
- **CSS:** `portal.css`, com a animação de entrada dos cartões (`animate-fadeInUp`).
- **Identidade:** o Portal é da gerência. O rodapé leva **só a marca do Governo do Estado** e o e-mail `gpp@seger.es.gov.br`. A marca da Rede de ELPI e o rodapé do SIGEMP não se aplicam ao Portal.

[↑ Voltar ao sumário](#sumario)

---

<a id="s9"></a>
## 9. Variações conhecidas (estado atual)

As diferenças abaixo existem hoje e **não são corrigidas por este guia**. Servem para que ninguém as copie por engano em telas novas. Qualquer correção é demanda própria, com aval da equipe.

| # | Variação | Onde | Padrão para telas novas |
|---|---|---|---|
| V1 | Barra de filtros com Tailwind direto, sem as classes `filtro-*` | Listagens com filtro, exceto Processos, Processos a Mapear e Áreas Responsáveis | [4.3](#s4-3) |
| V2 | Botão "Novo" com Tailwind próprio (`bg-blue-600 ... rounded`) fora da barra de filtros | Listagens simples, ex.: `estrutura/classificacoes.html` | [4.4](#s4-4) quando houver barra de filtros |
| V3 | Tabela sem `table-listagem` (espaçamento célula a célula) | 8 das 14 listagens | [4.6](#s4-6) |
| V4 | Classe `hover:bg-blue-100` nas linhas, sem efeito prático | Listagens anteriores à padronização do realce | [4.7](#s4-7) |
| V5 | Erros abaixo dos campos, sem o painel oficial e sem `novalidate` | `estrutura/form_tipodocumento.html`, `estrutura/form_sistema_ueci.html` | [5.7](#s5-7) |
| V6 | Painel de erros no estilo Bootstrap (`alert alert-danger`), com título próprio, e erros abaixo de dois campos de documento | `processos/form_processo.html` | [5.7](#s5-7) |
| V7 | Painel oficial, mas sem `novalidate` no `<form>` | `cadeiavalor/form_imagem_cadeia_valor.html`, `processosmapear/form_processomapear.html` | [5.7](#s5-7) |
| V8 | Modal de exclusão próprio (`#modal-confirmacao` + `abrirModalConfirmacao()`) em vez do modal global | `form_tipodocumento.html`, `form_sistema_ueci.html` e `form_classificacao.html` (que tem os dois) | [5.9](#s5-9) |
| V9 | `{% include 'navbar.html' %}` fora de bloco, no topo de listagens. Não tem efeito, porque a navbar já vem de `base.html` | 9 listagens | [3.1](#s3-1) |
| V10 | Regras sem uso preservadas: `.textarea-padrao` e `.modal`/`.btn*` do escopo `#form-usuario` | `formulario.css` | Não usar. Candidatas à limpeza |
| V11 | Estilos inline (`style=`) | Navbar, Cadeia de Valor e dashboard, entre outros | Preferir classes |

**Itens já registrados como adiados na Centralização do CSS:** estilos inline, limpeza de regras sem uso, retirada do Bootstrap (após o Acesso Cidadão) e compilação do Tailwind.

[↑ Voltar ao sumário](#sumario)

---

<a id="s10"></a>
## 10. Checklist para uma tela nova

**Toda tela interna:**

- [ ] Herda de `base.html` e usa os blocos `titulo` e `body`.
- [ ] Nenhum bloco `<style>` no template. Estilo próprio, só no arquivo do padrão, com `:where()` quando for de uma tela ([2.3](#s2-3)).
- [ ] Testada com **Ctrl+Shift+R** na primeira carga, porque em desenvolvimento os arquivos estáticos não têm hash no nome e o navegador pode usar o CSS antigo do cache.

**Listagem:**

- [ ] Título `h2` com contador ([4.2](#s4-2)).
- [ ] Barra com classes `filtro-*` e botões primário e secundário ([4.3](#s4-3), [4.4](#s4-4)).
- [ ] `<table class="realce-linhas table-listagem ...">` ([4.6](#s4-6), [4.7](#s4-7)).
- [ ] Zebrado `bg-white` / `bg-blue-50`, de preferência com `{% cycle %}`, e sem `hover:bg-*` nas linhas.
- [ ] Ícones de ação com `title` e condicionados às permissões ([4.8](#s4-8)).
- [ ] Linha vazia com `colspan` correto e paginação preservando os filtros ([4.9](#s4-9)).

**Detalhe:**

- [ ] Os quatro modos tratados no título e nos botões ([5.3](#s5-3)).
- [ ] `<form id="form-<nome>" ... novalidate>` e painel de erros oficial no topo ([5.7](#s5-7)).
- [ ] Campos em `fieldset disabled` na visualização e na exclusão ([5.5](#s5-5)).
- [ ] Botão principal azul e secundário cinza, à direita ([5.8](#s5-8)).
- [ ] Exclusão confirmada pelo modal global, com `$dispatch('abrir-modal-confirmacao', ...)` ([5.9](#s5-9)).

[↑ Voltar ao sumário](#sumario)
