# 📡 Redes de Computadores — Material Completo de Estudo

> **Do zero ao avançado.** Este material foi escrito para substituir aula + livro. Ele assume que você **nunca viu redes** e te leva, passo a passo, até o nível de prova avançada.

---

## Como usar este material

Cada tópico segue **sempre a mesma estrutura**, para você criar um ritmo de estudo:

| Nível | O que é | Para quê |
|---|---|---|
| 🟢 **Iniciante** | A ideia central em linguagem comum | Entender "o quê" |
| 🟡 **Intermediário** | A explicação técnica correta | Entender "como" |
| 🔴 **Avançado** | Detalhes, exceções e profundidade | Tirar nota alta / ir além |
| 🛠️ **Exemplos práticos** | Aplicação real | Fixar |
| 🧩 **Analogia** | Comparação com o dia a dia | Memorizar |
| ✏️ **Exercícios resolvidos** | Passo a passo lento | Aprender o método |
| 📝 **Exercícios propostos** | Para você fazer | Testar-se |

E ao final de cada tópico: **Resumo relâmpago**, **Dicas de prova**, **Erros comuns** e um **Mapa mental em texto**.

> 💡 **Dica de ouro:** redes é uma matéria de *prática*. Não basta ler — refaça os cálculos com papel e caneta. A primeira leitura é para entender; a segunda, para resolver junto.

---

## 🗺️ Sumário

- **Módulo 0 —** Fundamentos de numeração binária *(pré-requisito de tudo)*
- **Tópico 1 —** IPv4
- **Tópico 2 —** IPv6
- **Tópico 3 —** Bits, Máscaras e Cálculos de Rede
- **Tópico 4 —** CIDR
- **Tópico 5 —** VLSM
- **Tópico 6 —** NAT
- **Tópico 7 —** Simuladores de Redes e Virtualização
- **Tópico 8 —** Técnicas Básicas de Mitigação de Ataques
- **Tópico 9 —** Firewall e Regras CLI
- **Tópico 10 —** IDS e IPS
- **Apêndice A —** Tabela mestra de potências de 2
- **Apêndice B —** Tabela mestra de máscaras / CIDR
- **Apêndice C —** Simulado final + gabarito comentado

---
---

# Módulo 0 — Fundamentos de Numeração Binária

> ⚠️ **Leia este módulo antes de tudo.** IPv4, máscaras, CIDR e VLSM são, no fundo, *contas em binário*. Quem domina este módulo resolve o resto quase "no automático".

## 🟢 Nível Iniciante — por que existe o binário?

No dia a dia usamos o sistema **decimal** (base 10): temos 10 algarismos (0 a 9). Por que 10? Provavelmente porque temos 10 dedos.

O computador, por dentro, só consegue diferenciar **dois estados**: tem energia / não tem energia. Ligado / desligado. Por isso ele usa o sistema **binário** (base 2), que só tem **dois algarismos: 0 e 1**.

- Cada **0 ou 1** é chamado de **bit** (de *binary digit*).
- Um grupo de **8 bits** é chamado de **byte** (ou **octeto**, no mundo de redes).

> 🧩 **Analogia:** pense num interruptor de luz. Ele só sabe dizer "ligado" (1) ou "desligado" (0). Um bit é exatamente isso. Agora imagine uma fileira de 8 interruptores: combinando ligados e desligados, você consegue representar 256 "estados" diferentes. Esse painel de 8 interruptores é um byte.

## 🟡 Nível Intermediário — o peso de cada posição

No decimal, cada posição vale uma potência de 10. O número 365 significa:

```
 3        6        5
×100     ×10      ×1
=300  +  =60   +  =5    →  365
```

No binário é a mesma lógica, mas com **potências de 2**. Em um byte (8 bits), cada posição tem um "peso" fixo. **Decore esta régua — ela é a base de toda a matéria:**

```
 Posição:   8º   7º   6º   5º   4º   3º   2º   1º
 Peso:      128   64   32   16    8    4    2    1
```

Repare: começando da direita, cada peso é o **dobro** do anterior (1, 2, 4, 8, 16, 32, 64, 128).

> 💡 **Truque mental:** a soma de todos os pesos é `128+64+32+16+8+4+2+1 = 255`. Por isso o maior valor de um octeto é **255**, e o menor é **0**. São **256 valores** possíveis (0 a 255).

## 🔴 Nível Avançado — as duas conversões que você precisa dominar

### Conversão A → Binário para Decimal (a mais fácil)

Regra: onde tem **1**, você **soma** o peso daquela posição. Onde tem **0**, ignora.

Exemplo: converter `11000000`

```
Bits:    1    1    0    0    0    0    0    0
Peso:   128   64   32   16    8    4    2    1
Soma:   128 + 64 + 0  + 0  + 0  + 0  + 0  + 0  = 192
```

Resultado: **192**.

### Conversão B → Decimal para Binário (método da subtração)

Regra: você percorre os pesos **da esquerda para a direita** (do 128 até o 1). Em cada peso pergunte: *"cabe no que sobrou?"*
- Se **cabe** → escreve **1** e subtrai.
- Se **não cabe** → escreve **0** e segue.

Exemplo: converter `200` em binário.

| Peso | Cabe em 200? | Bit | O que sobra |
|---|---|---|---|
| 128 | Sim (200−128) | **1** | 72 |
| 64  | Sim (72−64)   | **1** | 8  |
| 32  | Não (32>8)    | **0** | 8  |
| 16  | Não (16>8)    | **0** | 8  |
| 8   | Sim (8−8)     | **1** | 0  |
| 4   | Não           | **0** | 0  |
| 2   | Não           | **0** | 0  |
| 1   | Não           | **0** | 0  |

Resultado: `200 = 11001000`. **Confira somando:** 128+64+8 = 200. ✔️

## ✏️ Exercícios resolvidos (passo a passo)

**1) Converta `10101100` para decimal.**

```
Bits:   1    0    1    0    1    1    0    0
Peso:  128   64   32   16    8    4    2    1
```
Some apenas onde há 1: `128 + 32 + 8 + 4 = 172`. → **172**

**2) Converta `172` para binário** (usando subtração):
- 128 cabe em 172 → 1, sobra 44
- 64 não cabe em 44 → 0
- 32 cabe em 44 → 1, sobra 12
- 16 não cabe em 12 → 0
- 8 cabe em 12 → 1, sobra 4
- 4 cabe em 4 → 1, sobra 0
- 2 → 0
- 1 → 0

Resultado: **`10101100`** (mesma régua do exercício 1, como esperado).

## 📝 Exercícios propostos

1. Converta para decimal: `11111111`, `10000001`, `00011110`.
2. Converta para binário: `255`, `128`, `1`, `130`, `192`.
3. Quantos valores diferentes cabem em **2 bytes** (16 bits)?

*(Gabarito no fim do Módulo 0.)*

## ⚡ Resumo relâmpago
- Bit = 0 ou 1. Byte/octeto = 8 bits.
- Régua de pesos: **128 64 32 16 8 4 2 1**.
- Bin→Dec: some os pesos onde há 1.
- Dec→Bin: subtraia da esquerda pra direita.
- 8 bits = 256 valores (0 a 255).

## 🎯 Dicas de prova
- **Escreva a régua de pesos no rascunho assim que a prova começar.** Ela resolve 80% das questões de IP.
- Sempre **confira** somando os bits de volta.

## 🚫 Erros comuns
- Inverter a ordem da régua (lembre: **128 fica à esquerda**).
- Esquecer um zero no meio e "deslocar" todos os bits.

## 🧠 Mapa mental (texto)
```
NUMERAÇÃO BINÁRIA
├── Bit (0/1) → Byte (8 bits) → 256 valores
├── Régua de pesos: 128 64 32 16 8 4 2 1
├── Bin → Dec: somar pesos dos 1s
└── Dec → Bin: subtrair da esquerda
```

> **Gabarito do Módulo 0:** **(1)** 255, 129, 30. **(2)** 11111111, 10000000, 00000001, 10000010, 11000000. **(3)** 2¹⁶ = **65.536** valores.

---
---

# Tópico 1 — IPv4 (Internet Protocol versão 4)

## 🟢 Nível Iniciante — o que é um IP?

Imagine que a internet é uma cidade gigante com bilhões de "casas" (computadores, celulares, servidores, geladeiras inteligentes...). Para uma carta chegar até a casa certa, cada casa precisa de um **endereço único**. Na internet, esse endereço é o **IP** (*Internet Protocol*).

O **IPv4** é a quarta versão desse sistema de endereçamento e ainda é o mais usado no mundo. Um endereço IPv4 se parece com isto:

```
192.168.0.1
```

São **quatro números separados por pontos**. Cada número pode ir de **0 a 255**.

> 🧩 **Analogia:** o IP é como o endereço completo de uma casa (rua, número, bairro, cidade). Sem ele, o "carteiro da internet" (os roteadores) não sabe para onde levar os dados.

## 🟡 Nível Intermediário — estrutura do IPv4

Um endereço IPv4 tem **32 bits** no total. Esses 32 bits são divididos em **4 grupos de 8 bits** (4 octetos). Cada octeto é escrito em decimal e separado por ponto — formato chamado de **decimal pontuado** (*dotted decimal*).

```
   192    .    168    .     0     .     1
 11000000   10101000   00000000   00000001
 └─8 bits┘  └─8 bits┘  └─8 bits┘  └─8 bits┘
            =  32 bits no total  =
```

Como cada octeto tem 8 bits (0 a 255) e há 4 octetos, o total de endereços possíveis é:

```
2³² = 4.294.967.296  (≈ 4,3 bilhões de endereços)
```

**Toda parte de um IP é composta por duas partes lógicas:**
- **Parte de rede (network):** identifica *a qual rede* o dispositivo pertence (como o nome da rua).
- **Parte de host:** identifica *o dispositivo específico* dentro dessa rede (como o número da casa).

Quem define onde termina a "rede" e começa o "host" é a **máscara de sub-rede** (veremos no Tópico 3).

## 🔴 Nível Avançado — classes de IP (A, B, C, D, E)

Antes do CIDR (Tópico 4), os IPs eram divididos em **classes**, definidas pelos **primeiros bits** do endereço. Hoje as classes são mais um conceito *histórico e de prova* do que prático — mas **cai muito em avaliação**.

A classe é identificada pelo valor do **primeiro octeto**:

| Classe | 1º octeto (decimal) | Bits iniciais | Máscara padrão | Uso |
|---|---|---|---|---|
| **A** | 1 – 126 | `0...` | 255.0.0.0 (/8) | Redes enormes (muitos hosts) |
| **B** | 128 – 191 | `10...` | 255.255.0.0 (/16) | Redes médias |
| **C** | 192 – 223 | `110...` | 255.255.255.0 (/24) | Redes pequenas |
| **D** | 224 – 239 | `1110...` | — | **Multicast** (grupo) |
| **E** | 240 – 255 | `1111...` | — | **Experimental/reservado** |

> ❓ **Cadê o 127?** O bloco `127.x.x.x` é reservado para **loopback** (veja abaixo), por isso a classe A "pula" de 126 para 128.

**Como decorar as faixas (truque):**
- Classe A começa o primeiro bit em 0 → vai de 0 a 127.
- Classe B começa em 10 → 128 a 191.
- Classe C começa em 110 → 192 a 223.
- Cada faixa seguinte é a metade da anterior somada ao limite.

### IP público × IP privado

Nem todo IP pode trafegar na internet. Existem faixas **reservadas para uso privado** (redes internas, como a da sua casa ou empresa). Esses IPs **não são roteáveis na internet** — eles "morrem" na borda da rede e só funcionam graças ao NAT (Tópico 6).

| Classe | Faixa privada (RFC 1918) | Notação CIDR |
|---|---|---|
| A | 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| B | 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| C | 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

Todo o resto (que não seja privado, loopback, etc.) é considerado **IP público** — único no mundo e gerenciado por entidades como a IANA/registradores regionais.

### Endereços especiais: Loopback e APIPA

- **Loopback (`127.0.0.1`):** é o endereço que o computador usa para "falar consigo mesmo". Todo o bloco `127.0.0.0/8` é reservado. Útil para testar se a pilha de rede do próprio PC está funcionando. Apelido clássico: **localhost**.
- **APIPA (`169.254.0.0/16`):** *Automatic Private IP Addressing*. Quando um dispositivo está configurado para pegar IP automático (DHCP) mas **não encontra nenhum servidor DHCP**, ele se autoatribui um endereço dessa faixa `169.254.x.x`. 

> 🔎 **Sinal de problema na prática:** se a sua máquina está com um IP `169.254.x.x`, quase sempre significa que **o DHCP falhou** (cabo solto, roteador travado, etc.).

## 🛠️ Exemplos práticos

1. **`192.168.0.1`** → 1º octeto = 192 → **Classe C**, **privado** (rede doméstica típica; geralmente é o roteador).
2. **`10.10.5.20`** → 1º octeto = 10 → **Classe A**, **privado** (rede corporativa interna).
3. **`8.8.8.8`** → 1º octeto = 8 → **Classe A**, **público** (é o DNS público do Google).
4. **`127.0.0.1`** → **Loopback** (o próprio computador).
5. **`169.254.13.7`** → **APIPA** (DHCP falhou).

## 🧩 Analogias do dia a dia
- **IP público** = seu endereço residencial completo, que qualquer pessoa do mundo pode usar para te mandar uma carta.
- **IP privado** = o número do seu apartamento *dentro* de um prédio. Lá fora ninguém usa "ap. 32" sem saber o endereço do prédio; só faz sentido dentro do condomínio.
- **NAT** (spoiler do Tópico 6) = o **porteiro** do prédio, que recebe as cartas no endereço público e distribui para o apartamento certo.

## ✏️ Exercícios resolvidos

**1) Classifique o IP `172.20.1.1` (classe, público/privado).**
- Passo 1 — olhe o **primeiro octeto**: 172. Está na faixa 128–191 → **Classe B**.
- Passo 2 — verifique se é privado: a faixa privada da classe B é `172.16.0.0 – 172.31.255.255`. O segundo octeto (20) está entre 16 e 31 → **é privado**.
- **Resposta:** Classe B, privado.

**2) `200.150.30.10` é público ou privado?**
- Primeiro octeto 200 → Classe C (192–223).
- Faixa privada da classe C é só `192.168.x.x`. Como começa com 200, **não é privado** → **público**.

## 📝 Exercícios propostos
1. Classifique (classe + público/privado): `11.0.0.5`, `192.168.100.4`, `172.32.0.1`, `224.0.0.9`, `127.5.5.5`.
2. Qual a máscara padrão de um endereço classe B?
3. Por que `172.32.0.1` **não** é um IP privado, mesmo começando com 172?

> **Gabarito:** **(1)** 11.0.0.5 = A/público; 192.168.100.4 = C/privado; 172.32.0.1 = B/público (32 está fora de 16–31); 224.0.0.9 = D/multicast; 127.5.5.5 = loopback. **(2)** 255.255.0.0 (/16). **(3)** Porque a faixa privada vai só até 172.**31**; o 32 já está fora.

## ⚡ Resumo relâmpago
- IPv4 = 32 bits = 4 octetos (0–255) = ~4,3 bilhões de endereços.
- Classes: A(1–126), B(128–191), C(192–223), D(224–239 multicast), E(240–255).
- Privados: 10/8, 172.16/12, 192.168/16. Loopback: 127/8. APIPA: 169.254/16.

## 🎯 Dicas de prova
- A classe **sempre** se decide pelo **primeiro octeto**. Memorize os limites 126/127/128, 191/192, 223/224.
- Pegadinha clássica: 172.16 a 172.31 é privado; **172.32 já é público**.

## 🚫 Erros comuns
- Confundir classe D (multicast) com endereço de host normal.
- Achar que **todo** 172.x é privado (só 172.16–172.31).
- Esquecer que 127 não é classe A "comum" — é loopback.

## 🧠 Mapa mental (texto)
```
IPv4 (32 bits, 4 octetos)
├── Estrutura: parte de REDE + parte de HOST
├── Classes (pelo 1º octeto)
│   ├── A 1–126   (/8)
│   ├── B 128–191 (/16)
│   ├── C 192–223 (/24)
│   ├── D 224–239 (multicast)
│   └── E 240–255 (experimental)
├── Público vs Privado (RFC 1918): 10/8 · 172.16/12 · 192.168/16
└── Especiais: 127.0.0.1 (loopback) · 169.254 (APIPA)
```

---
---

# Tópico 2 — IPv6 (Internet Protocol versão 6)

## 🟢 Nível Iniciante — por que criaram o IPv6?

O IPv4 tem "apenas" ~4,3 bilhões de endereços. Quando ele foi criado (anos 1980), isso parecia infinito. Mas com a explosão de celulares, computadores, TVs, câmeras e dispositivos IoT, **os endereços IPv4 acabaram** (o evento é chamado de *exhaustion*).

A solução foi criar o **IPv6**, com uma quantidade **absurdamente maior** de endereços. Enquanto o IPv4 tem 32 bits, o IPv6 tem **128 bits**.

> 🧩 **Analogia da escala:** se o IPv4 fosse capaz de endereçar um grão de areia, o IPv6 conseguiria endereçar **vários planetas inteiros cobertos de areia**. Na prática, há endereços IPv6 suficientes para dar **trilhões** deles para cada pessoa do planeta.

Um endereço IPv6 se parece com isto:

```
2001:0db8:85a3:0000:0000:8a2e:0370:7334
```

## 🟡 Nível Intermediário — estrutura do IPv6

- **128 bits** no total (4× o tamanho do IPv4).
- Escrito em **hexadecimal** (base 16), não em decimal.
- Dividido em **8 grupos de 16 bits**, separados por **dois-pontos** `:` (e não por ponto).
- Cada grupo (também chamado *hexteto*) tem 4 dígitos hexadecimais.

```
2001 : 0db8 : 85a3 : 0000 : 0000 : 8a2e : 0370 : 7334
└16b┘  └16b┘  └16b┘  └16b┘  └16b┘  └16b┘  └16b┘  └16b┘
                = 128 bits no total =
```

**Total de endereços:**
```
2¹²⁸ ≈ 3,4 × 10³⁸  (340 undecilhões)
```

### Hexadecimal em 30 segundos
O hexadecimal usa 16 símbolos: `0 1 2 3 4 5 6 7 8 9 A B C D E F`. Os valores de A a F representam 10 a 15:

| Hex | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Dec | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |

Cada dígito hex representa exatamente **4 bits** (porque 2⁴ = 16). Por isso 4 dígitos hex = 16 bits = um grupo do IPv6.

## 🔴 Nível Avançado — regras de abreviação

Endereços IPv6 são longos, então existem **duas regras oficiais** para encurtá-los. **Cai muito em prova.**

### Regra 1 — Omitir zeros à esquerda de cada grupo
Em cada grupo de 4 dígitos, você pode remover os **zeros que estão à esquerda** (não os do meio nem os do fim).

```
0db8 → db8
0000 → 0
0370 → 370
```

### Regra 2 — Substituir uma sequência de grupos zerados por `::`
Uma sequência de **um ou mais grupos inteiros de zeros** pode ser substituída por **`::`** (dois-pontos duplos). **Mas isso só pode ser feito UMA vez** no endereço (senão ficaria ambíguo saber quantos grupos o `::` representa).

**Exemplo completo, passo a passo:**

```
Original:   2001:0db8:85a3:0000:0000:8a2e:0370:7334
Regra 1:    2001: db8:85a3:   0:   0:8a2e: 370:7334
Regra 2:    2001:db8:85a3::8a2e:370:7334
```

(Os dois grupos `0000:0000` viraram `::`.)

> ⚠️ **Por que só um `::`?** Imagine `2001::25::1`. Quantos grupos de zero há em cada `::`? Impossível saber. Por isso a regra: **apenas um `::` por endereço**.

**Outro exemplo — endereço de loopback:**
```
0000:0000:0000:0000:0000:0000:0000:0001
→ ::1
```

### Tipos de endereço IPv6

O IPv6 **não tem broadcast** (isso é uma mudança importante em relação ao IPv4!). Ele trabalha com três tipos:

| Tipo | O que faz | Analogia |
|---|---|---|
| **Unicast** | Um-para-um. Entrega a **um único** destino. | Ligar para uma pessoa específica |
| **Multicast** | Um-para-muitos (de um grupo). Entrega a **todos os membros de um grupo**. | Lista de transmissão / grupo |
| **Anycast** | Um-para-o-mais-próximo. Vários dispositivos compartilham o mesmo endereço; entrega ao **mais próximo**. | Ligar para "0800" e cair na central mais perto |

**Subtipos de unicast importantes:**
- **Global Unicast (`2000::/3`):** o "IP público" do IPv6, roteável na internet.
- **Link-Local (`fe80::/10`):** válido apenas no enlace local (a própria rede). Todo dispositivo IPv6 tem um. Não é roteável.
- **Unique Local (`fc00::/7`, na prática `fd00::/8`):** equivalente aos IPs privados do IPv4.

**Endereços multicast** começam com **`ff00::/8`** (ou seja, sempre iniciam com `ff`).

## 🛠️ Exemplos práticos

1. **Abreviar** `fe80:0000:0000:0000:0204:61ff:fe9d:f156`:
   - Regra 1: `fe80:0:0:0:204:61ff:fe9d:f156`
   - Regra 2: `fe80::204:61ff:fe9d:f156` → é um endereço **link-local** (começa com fe80).
2. **`::1`** → loopback (equivale ao 127.0.0.1 do IPv4).
3. **`ff02::1`** → multicast "todos os nós do enlace".

## 🧩 Analogias do dia a dia
- **IPv4 esgotando** = uma cidade que ficou sem números de casa disponíveis e teve que adotar um novo padrão de numeração (IPv6) com muito mais combinações.
- **`::` (abreviação)** = quando você diz "rua 1.500" em vez de "rua mil e quinhentos" — é a mesma coisa, só mais curto.

## ✏️ Exercícios resolvidos

**1) Abrevie ao máximo: `2001:0db8:0000:0000:0000:ff00:0042:8329`.**
- Regra 1 (zeros à esquerda): `2001:db8:0:0:0:ff00:42:8329`
- Regra 2 (sequência de zeros → `::`): os três grupos `0:0:0` viram `::`
- **Resposta:** `2001:db8::ff00:42:8329`

**2) Expanda o endereço abreviado `2001:db8::1`.**
- Há 3 grupos visíveis (`2001`, `db8`, `1`). Faltam `8 − 3 = 5` grupos, que o `::` representa como zeros.
- **Resposta:** `2001:0db8:0000:0000:0000:0000:0000:0001`

## 📝 Exercícios propostos
1. Abrevie: `fe80:0000:0000:0000:0000:0000:0000:0001`.
2. Quantos bits tem um endereço IPv6? E quantos grupos?
3. Qual a diferença entre **multicast** e **anycast**?
4. O IPv6 tem broadcast? Justifique.

> **Gabarito:** **(1)** `fe80::1`. **(2)** 128 bits; 8 grupos de 16 bits. **(3)** Multicast entrega a *todos* do grupo; anycast entrega só ao membro *mais próximo*. **(4)** Não. O IPv6 eliminou o broadcast e usa multicast no lugar.

## ⚡ Resumo relâmpago
- IPv6 = 128 bits, hexadecimal, 8 grupos separados por `:`.
- Regra 1: tira zeros à esquerda. Regra 2: `::` substitui sequência de zeros (só **uma vez**).
- Tipos: **unicast**, **multicast** (ff00::/8), **anycast**. **Sem broadcast.**
- Loopback = `::1`. Link-local = `fe80::/10`.

## 🎯 Dicas de prova
- O `::` só aparece **uma vez** por endereço — questão de pegadinha garantida.
- Multicast no IPv6 sempre começa com **ff**.
- Se a prova pedir "expandir", conte os grupos visíveis e complete até 8 com zeros.

## 🚫 Erros comuns
- Usar `::` duas vezes.
- Confundir o separador: IPv4 usa **ponto**, IPv6 usa **dois-pontos**.
- Remover zeros do **fim** ou do **meio** de um grupo (só pode os da **esquerda**).

## 🧠 Mapa mental (texto)
```
IPv6 (128 bits, hexadecimal, 8 grupos)
├── Por quê? IPv4 esgotou (~4,3 bi era pouco)
├── Abreviação
│   ├── Regra 1: tira zeros à esquerda
│   └── Regra 2: :: (uma vez só) p/ grupos zerados
├── Tipos: Unicast · Multicast (ff00::/8) · Anycast
│         (NÃO existe broadcast)
└── Especiais: ::1 (loopback) · fe80::/10 (link-local)
```

---
---

# Tópico 3 — Bits, Máscaras e Cálculos de Rede

> 🏆 **Este é o coração da matéria.** Se você dominar este tópico, CIDR e VLSM viram consequência. Vá com calma e refaça cada conta.

## 🟢 Nível Iniciante — a ideia da máscara

Vimos que um IP tem duas partes: **rede** e **host**. Mas olhando só para `192.168.1.10`, como saber onde termina a rede e começa o host?

É aí que entra a **máscara de sub-rede** (*subnet mask*). Ela funciona como um "molde" que diz: *"estes bits são a rede; aqueles são o host"*.

A máscara mais comum é:
```
255.255.255.0
```
Ela significa: "os 3 primeiros octetos são **rede**; o último é **host**".

> 🧩 **Analogia:** imagine um endereço "Rua das Flores, 10". A máscara é a regra que diz quais palavras são o **nome da rua** (a rede) e qual é o **número da casa** (o host). Em `255.255.255.0`, "rua" = primeiros 3 octetos, "casa" = último octeto.

## 🟡 Nível Intermediário — máscara em binário

A máscara, em binário, é uma sequência de **1s seguidos de 0s**, sem misturar:
- Os **1s** marcam a parte de **rede**.
- Os **0s** marcam a parte de **host**.

```
Máscara:  255.255.255.0
Binário:  11111111.11111111.11111111.00000000
          └──── 24 bits de rede ───┘└8 host┘
```

Por isso `255.255.255.0` também é escrito como **/24** (24 bits "ligados" para rede). Essa contagem de bits é a notação **CIDR** (Tópico 4).

**As máscaras possíveis em um octeto** (lembre da régua de pesos somando da esquerda):

| Bits de rede no octeto | Binário | Valor decimal |
|---|---|---|
| 0 | 00000000 | 0 |
| 1 | 10000000 | 128 |
| 2 | 11000000 | 192 |
| 3 | 11100000 | 224 |
| 4 | 11110000 | 240 |
| 5 | 11111000 | 248 |
| 6 | 11111100 | 252 |
| 7 | 11111110 | 254 |
| 8 | 11111111 | 255 |

> 💡 **Memorize esta coluna:** `128, 192, 224, 240, 248, 252, 254, 255`. Toda máscara válida tem um desses valores em cada octeto.

## 🔴 Nível Avançado — calculando os 4 valores fundamentais

Dado um IP e uma máscara, você precisa saber calcular **quatro coisas**:
1. **Endereço de rede** (o primeiro endereço; identifica a rede)
2. **Endereço de broadcast** (o último endereço; fala com todos da rede)
3. **Primeiro host válido**
4. **Último host válido**

E uma quinta: **quantos hosts** a rede comporta.

### A fórmula dos hosts
Se `h` é o número de **bits de host** (os zeros da máscara):
```
Hosts utilizáveis = 2^h − 2
```
**Por que o −2?** Porque dois endereços são **reservados** e não podem ser dados a um dispositivo:
- O **endereço de rede** (todos os bits de host = 0).
- O **endereço de broadcast** (todos os bits de host = 1).

### O método do "tamanho do bloco" (block size)
Esta é a técnica **mais rápida** para a prova, sem precisar converter tudo em binário.

**Passo 1 —** Olhe a máscara e ache o **octeto interessante** (o último octeto que **não** é 0 nem 255 — onde a rede "é dividida").

**Passo 2 —** Calcule o **tamanho do bloco**:
```
Bloco = 256 − (valor do octeto interessante na máscara)
```

**Passo 3 —** As redes começam de 0 e sobem de "bloco em bloco" naquele octeto. Encontre em qual bloco o seu IP cai.

**Passo 4 —**
- **Endereço de rede** = início do bloco.
- **Broadcast** = próximo bloco − 1.
- **Primeiro host** = rede + 1.
- **Último host** = broadcast − 1.

## ✏️ Exercícios resolvidos (passo a passo lento)

### Exercício resolvido A — `192.168.10.45/27`

**Dados:** IP `192.168.10.45`, máscara /27.

**Passo 1 — descobrir a máscara decimal.**
/27 = 11111111.11111111.11111111.**111**00000. O último octeto tem 3 bits de rede = `11100000` = **224**.
Máscara = `255.255.255.224`. O **octeto interessante** é o 4º (224).

**Passo 2 — tamanho do bloco.**
```
Bloco = 256 − 224 = 32
```
As sub-redes vão de 32 em 32 no último octeto: `0, 32, 64, 96, 128, ...`

**Passo 3 — em qual bloco está o 45?**
45 está entre 32 e 63 → bloco que **começa em 32**.

**Passo 4 — calcular tudo.**
- **Rede:** `192.168.10.32`
- **Broadcast:** próximo bloco (64) menos 1 = `192.168.10.63`
- **Primeiro host:** `192.168.10.33`
- **Último host:** `192.168.10.62`
- **Hosts utilizáveis:** h = 5 bits de host → 2⁵ − 2 = **30 hosts**

✔️ **Confira:** de .33 a .62 são exatamente 30 endereços.

### Exercício resolvido B — `172.16.0.0/20`

**Passo 1 — máscara.** /20 = 11111111.11111111.**1111**0000.00000000.
O 3º octeto tem 4 bits = `11110000` = **240**. Máscara = `255.255.240.0`. **Octeto interessante = 3º**.

**Passo 2 — bloco.** `256 − 240 = 16`. Sub-redes sobem de 16 em 16 **no 3º octeto**: `0, 16, 32, 48...`

**Passo 3 — onde cai o 0 (3º octeto)?** No bloco que começa em 0 (vai de 0 a 15 no 3º octeto).

**Passo 4:**
- **Rede:** `172.16.0.0`
- **Broadcast:** próximo bloco é `172.16.16.0`; menos 1 = `172.16.15.255`
- **Primeiro host:** `172.16.0.1`
- **Último host:** `172.16.15.254`
- **Hosts:** h = 12 bits (8 do 4º octeto + 4 do 3º) → 2¹² − 2 = **4.094 hosts**

## 📝 Exercícios propostos
Para cada caso, encontre rede, broadcast, 1º host, último host e nº de hosts:
1. `10.0.0.130/26`
2. `192.168.1.200/28`
3. `172.16.50.10/22`

> **Gabarito:**
> **(1) /26** → máscara .192, bloco 64. 130 cai no bloco 128. Rede `10.0.0.128`, broadcast `10.0.0.191`, hosts `.129`–`.190`, **62 hosts**.
> **(2) /28** → máscara .240, bloco 16. 200 cai no bloco 192. Rede `192.168.1.192`, broadcast `192.168.1.207`, hosts `.193`–`.206`, **14 hosts**.
> **(3) /22** → máscara 255.255.252.0, bloco 4 no 3º octeto. 50 cai no bloco 48 (48–51). Rede `172.16.48.0`, broadcast `172.16.51.255`, hosts `172.16.48.1`–`172.16.51.254`, **1.022 hosts**.

## ⚡ Resumo relâmpago
- Máscara = 1s (rede) + 0s (host), sem misturar.
- Valores válidos por octeto: 128 192 224 240 248 252 254 255.
- **Bloco = 256 − octeto interessante**. Redes sobem de bloco em bloco.
- Rede = início do bloco; broadcast = próximo bloco − 1.
- Hosts = **2^(bits de host) − 2**.

## 🎯 Dicas de prova
- Sempre identifique primeiro o **octeto interessante** e o **tamanho do bloco**. É o atalho que economiza tempo.
- Decore que /24 = 256 endereços, e cada bit a mais **divide pela metade** (/25 = 128, /26 = 64...).

## 🚫 Erros comuns
- Esquecer o **−2** na conta de hosts.
- Confundir endereço de **rede** (todos host = 0) com o **primeiro host** (rede + 1).
- Aplicar o bloco no octeto errado.

## 🧠 Mapa mental (texto)
```
CÁLCULOS DE REDE
├── Máscara: 1s (rede) + 0s (host)
├── Octeto interessante → Bloco = 256 − valor
├── Rede = início do bloco
├── Broadcast = próximo bloco − 1
├── 1º host = rede+1 | último = broadcast−1
└── Hosts = 2^(bits host) − 2
```

---
---

# Tópico 4 — CIDR (Classless Inter-Domain Routing)

## 🟢 Nível Iniciante — o problema que o CIDR resolveu

Lembra das classes (A, B, C)? Elas eram **engessadas**. Suponha que uma empresa precise de **300 hosts**:
- Uma rede classe C (/24) dá só 254 hosts → **não cabe**.
- Uma rede classe B (/16) dá 65.534 hosts → **sobra um absurdo** (desperdício de mais de 65 mil endereços!).

Esse desperdício estava acabando com os IPs rapidamente. A solução foi o **CIDR**: esquecer as classes fixas e deixar a gente escolher **exatamente quantos bits** queremos para a rede.

> 🧩 **Analogia:** as classes eram como comprar sapatos só em 3 tamanhos (P, M, G). Se seu pé é "M e meio", você sofria. O CIDR é a alfaiataria: faz a rede **sob medida**.

## 🟡 Nível Intermediário — a notação `/n`

CIDR usa a notação **barra-número** (`/24`, `/16`, `/30`...). O número indica **quantos bits são de rede**.

```
192.168.1.0/24  →  24 bits de rede, 8 de host
10.0.0.0/8      →   8 bits de rede, 24 de host
172.16.0.0/30   →  30 bits de rede, 2 de host
```

A relação com a máscara é **direta**: o `/n` é só a forma curta de escrever a máscara.

| CIDR | Máscara decimal | Hosts utilizáveis |
|---|---|---|
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /26 | 255.255.255.192 | 62 |
| /27 | 255.255.255.224 | 30 |
| /28 | 255.255.255.240 | 14 |
| /29 | 255.255.255.248 | 6 |
| /30 | 255.255.255.252 | 2 |

> 💡 **Padrão visível:** cada vez que o `/n` aumenta em 1, a rede fica **pela metade** (e os hosts caem). /24 = 254, /25 = 126, /26 = 62...

## 🔴 Nível Avançado — escolhendo o `/n` certo e agregando rotas

### Escolher o prefixo a partir do número de hosts
Pergunta típica: *"Preciso de N hosts. Qual o menor prefixo (maior /n) que serve?"*

**Método:** ache o menor `h` (bits de host) tal que `2^h − 2 ≥ N`. Depois, `/n = 32 − h`.

**Exemplo:** preciso de **300 hosts**.
- 2⁸ − 2 = 254 → não cabe.
- 2⁹ − 2 = 510 → cabe! Então h = 9 bits de host.
- `/n = 32 − 9 = /23`. Máscara `255.255.254.0` (510 hosts). **Sob medida, sem o desperdício do /16.**

### Sumarização / agregação de rotas (supernetting)
CIDR também permite **juntar várias redes pequenas em uma rota só**, deixando as tabelas de roteamento menores. Isso é o oposto de subdividir.

**Exemplo:** as quatro redes
```
192.168.0.0/24
192.168.1.0/24
192.168.2.0/24
192.168.3.0/24
```
podem ser anunciadas como **uma única rota** `192.168.0.0/22`, porque os 22 primeiros bits são comuns a todas. Isso é **agregação** (ou sumarização).

> 🔎 **Como achar a sumária:** escreva os endereços em binário e veja **quantos bits da esquerda são iguais em todos**. Esse número é o `/n` da rota agregada.

## 🛠️ Exemplos práticos
1. `200.10.10.0/26` → 62 hosts por rede; é um "pedaço" de uma rede classe C dividida em 4.
2. Um link ponto-a-ponto entre dois roteadores usa **/30** (2 hosts: um em cada ponta) — econômico e padrão de mercado.
3. Provedores anunciam blocos grandes (ex.: `/19`, `/20`) na internet usando CIDR.

## 🧩 Analogia
- **Sumarização de rotas** = em vez de listar "casas 1, 2, 3 e 4 da rua X" no GPS, você diz só "**quarteirão X**". Uma instrução cobre todas.

## ✏️ Exercícios resolvidos

**1) Uma rede precisa de 100 hosts. Qual o melhor prefixo CIDR?**
- 2⁶ − 2 = 62 → não cabe.
- 2⁷ − 2 = 126 → cabe. h = 7.
- /n = 32 − 7 = **/25** (máscara 255.255.255.128, 126 hosts).

**2) Quantos hosts utilizáveis tem um /22?**
- /22 → 32 − 22 = 10 bits de host.
- 2¹⁰ − 2 = **1.022 hosts**.

## 📝 Exercícios propostos
1. Qual o menor prefixo (maior /n) para **50 hosts**? E para **1.000 hosts**?
2. Converta para máscara decimal: /29, /19, /12.
3. As redes `10.1.4.0/24`, `10.1.5.0/24`, `10.1.6.0/24` e `10.1.7.0/24` podem ser sumarizadas? Em qual prefixo?

> **Gabarito:** **(1)** 50 hosts → /26 (62); 1.000 hosts → /22 (1.022). **(2)** /29 = 255.255.255.248; /19 = 255.255.224.0; /12 = 255.240.0.0. **(3)** Sim → `10.1.4.0/22` (os 22 primeiros bits são comuns).

## ⚡ Resumo relâmpago
- CIDR = endereçamento **sem classes**, com prefixo `/n` = nº de bits de rede.
- Cada +1 no /n divide a rede pela metade.
- Para escolher: ache `h` com `2^h − 2 ≥ hosts`, então `/n = 32 − h`.
- Sumarização junta redes contíguas em uma rota só.

## 🎯 Dicas de prova
- Tenha a tabela /24→/30 na ponta da língua.
- "Qual prefixo para X hosts?" → suba potências de 2 até passar de X, lembrando do **−2**.

## 🚫 Erros comuns
- Escolher o /n que dá **menos** hosts que o necessário (esqueceu o −2).
- Confundir "mais bits de rede" com "mais hosts" — é o **contrário**.

## 🧠 Mapa mental (texto)
```
CIDR (sem classes, prefixo /n)
├── /n = bits de rede | 32−n = bits de host
├── +1 no /n → metade dos hosts
├── Escolher prefixo: menor h com 2^h−2 ≥ hosts
└── Sumarização: juntar redes contíguas (bits comuns)
```

---
---

# Tópico 5 — VLSM (Variable Length Subnet Mask)

## 🟢 Nível Iniciante — a ideia

Imagine que você tem **uma** rede e precisa dividi-la entre vários setores de **tamanhos diferentes**:
- Vendas: 50 computadores
- TI: 25 computadores
- Um link entre dois roteadores: 2 endereços

Se você usar a **mesma máscara para todos** (subnetting tradicional), terá que escolher uma que caiba no maior setor — e vai **desperdiçar** muitos endereços nos setores pequenos.

O **VLSM** (Máscara de Sub-rede de Tamanho Variável) resolve isso: ele usa **máscaras diferentes para cada sub-rede**, dando a cada setor **exatamente o tamanho de que precisa**. É "subnetting dentro do subnetting".

> 🧩 **Analogia:** VLSM é como cortar um bolo em **pedaços de tamanhos diferentes** conforme a fome de cada pessoa — em vez de cortar tudo igual e jogar bolo fora.

## 🟡 Nível Intermediário — por que e quando usar

- **Por quê:** economiza endereços IP (essencial no IPv4, que é escasso).
- **Quando:** sempre que os setores/sub-redes têm **necessidades de tamanho diferentes**.
- **Pré-requisito:** roteamento que suporte VLSM (protocolos *classless* como RIPv2, OSPF, EIGRP — não o RIPv1 antigo).

**A regra de ouro do VLSM:**
> **Sempre aloque primeiro a sub-rede que precisa de MAIS hosts, depois vá descendo até a menor.**

Isso evita "buracos" e sobreposição de endereços.

## 🔴 Nível Avançado — passo a passo completo (exemplo real)

**Cenário:** você recebeu a rede `192.168.1.0/24` (256 endereços) e precisa atender:

| Setor | Hosts necessários |
|---|---|
| Vendas | 50 |
| TI | 25 |
| RH | 10 |
| Gerência | 5 |
| Link WAN (ponto-a-ponto) | 2 |

### Passo 1 — Ordene do maior para o menor
Já está: Vendas (50) → TI (25) → RH (10) → Gerência (5) → WAN (2).

### Passo 2 — Para cada um, ache o prefixo e o tamanho do bloco

Use `2^h − 2 ≥ hosts`:

| Setor | Hosts | h (bits) | 2^h−2 | Prefixo | Bloco (endereços) |
|---|---|---|---|---|---|
| Vendas | 50 | 6 | 62 | /26 | 64 |
| TI | 25 | 5 | 30 | /27 | 32 |
| RH | 10 | 4 | 14 | /28 | 16 |
| Gerência | 5 | 3 | 6 | /29 | 8 |
| WAN | 2 | 2 | 2 | /30 | 4 |

### Passo 3 — Aloque em sequência, começando em `.0`

Comece no primeiro endereço e vá "empilhando" os blocos, do maior para o menor:

**Vendas — /26 (bloco 64):**
- Rede `192.168.1.0`, hosts `.1`–`.62`, broadcast `.63`

**TI — /27 (bloco 32):** começa onde Vendas terminou (`.64`)
- Rede `192.168.1.64`, hosts `.65`–`.94`, broadcast `.95`

**RH — /28 (bloco 16):** começa em `.96`
- Rede `192.168.1.96`, hosts `.97`–`.110`, broadcast `.111`

**Gerência — /29 (bloco 8):** começa em `.112`
- Rede `192.168.1.112`, hosts `.113`–`.118`, broadcast `.119`

**WAN — /30 (bloco 4):** começa em `.120`
- Rede `192.168.1.120`, hosts `.121`–`.122`, broadcast `.123`

### Passo 4 — Tabela final de endereçamento

| Setor | Rede | Faixa de hosts | Broadcast | Máscara |
|---|---|---|---|---|
| Vendas | 192.168.1.0/26 | .1 – .62 | .63 | 255.255.255.192 |
| TI | 192.168.1.64/27 | .65 – .94 | .95 | 255.255.255.224 |
| RH | 192.168.1.96/28 | .97 – .110 | .111 | 255.255.255.240 |
| Gerência | 192.168.1.112/29 | .113 – .118 | .119 | 255.255.255.248 |
| WAN | 192.168.1.120/30 | .121 – .122 | .123 | 255.255.255.252 |

**Sobra livre:** `192.168.1.124` até `.255` (ainda disponível para crescimento futuro). 🎉

> 🔑 **Por que ordenar do maior pro menor funciona?** Porque cada bloco começa exatamente onde o anterior termina, e blocos maiores precisam "se alinhar" a endereços múltiplos do seu tamanho. Começando pelo maior, o alinhamento sai naturalmente certo.

## 🛠️ Exemplo prático extra
Um link ponto-a-ponto entre roteadores **sempre** usa `/30` no VLSM (2 hosts úteis: uma ponta em cada roteador). É o uso mais clássico de "economia" do VLSM — usar /30 em vez de "queimar" uma rede /24 inteira só para dois endereços.

## 🧩 Analogia
- VLSM = organizar uma estante onde cada prateleira tem **altura diferente** conforme o tamanho dos livros, em vez de prateleiras todas iguais com livros pequenos sobrando espaço.

## ✏️ Exercício resolvido

**Divida `10.0.0.0/24` para: Setor A (60 hosts), Setor B (12 hosts), Setor C (2 hosts).**

**1. Ordene:** A(60) → B(12) → C(2).

**2. Prefixos:**
- A: 60 hosts → 2⁶−2=62 → **/26** (bloco 64).
- B: 12 hosts → 2⁴−2=14 → **/28** (bloco 16).
- C: 2 hosts → 2²−2=2 → **/30** (bloco 4).

**3. Aloque:**
- **A:** `10.0.0.0/26` → hosts .1–.62, broadcast .63
- **B:** começa em .64 → `10.0.0.64/28` → hosts .65–.78, broadcast .79
- **C:** começa em .80 → `10.0.0.80/30` → hosts .81–.82, broadcast .83

**Sobra:** .84 – .255 livre.

## 📝 Exercícios propostos
1. Divida `172.16.0.0/24` para: Marketing (100 hosts), Suporte (28 hosts), Diretoria (10 hosts), Link WAN (2 hosts). Monte a tabela completa.
2. Por que não se deve alocar a sub-rede menor primeiro?
3. Qual prefixo você usaria para um link ponto-a-ponto? Quantos endereços ele "gasta"?

> **Gabarito (1):**
> - Marketing: 100→/25 (bloco 128) → `172.16.0.0/25`, hosts .1–.126, bcast .127
> - Suporte: 28→/27 (bloco 32) → `172.16.0.128/27`, hosts .129–.158, bcast .159
> - Diretoria: 10→/28 (bloco 16) → `172.16.0.160/28`, hosts .161–.174, bcast .175
> - WAN: 2→/30 (bloco 4) → `172.16.0.176/30`, hosts .177–.178, bcast .179
>
> **(2)** Porque os blocos maiores precisam de alinhamento; alocando pequenos primeiro, você cria "buracos" e pode não conseguir encaixar os grandes. **(3)** /30 (gasta 4 endereços: rede, 2 hosts, broadcast). *Obs.: alguns ambientes usam /31 — RFC 3021 — para pontos-a-ponto, com 2 endereços e sem broadcast.*

## ⚡ Resumo relâmpago
- VLSM = máscaras **diferentes** para sub-redes de **tamanhos diferentes** → economia de IP.
- **Sempre aloque do MAIOR para o MENOR.**
- Para cada sub-rede: prefixo via `2^h−2 ≥ hosts`; próximo bloco começa onde o anterior termina.
- Links ponto-a-ponto: /30.

## 🎯 Dicas de prova
- Monte sempre a **tabela ordenada** (setor, hosts, h, prefixo, bloco) antes de alocar. Organização = nota.
- Confira: a próxima rede sempre começa no **broadcast anterior + 1**.

## 🚫 Erros comuns
- **Não ordenar** do maior para o menor (causa sobreposição).
- Errar o tamanho do bloco e sobrepor faixas.
- Dar o endereço de rede ou de broadcast a um host.

## 🧠 Mapa mental (texto)
```
VLSM (máscaras variáveis)
├── Objetivo: economizar IPs (sob medida)
├── REGRA DE OURO: maior → menor
├── Para cada sub-rede:
│   ├── h tal que 2^h−2 ≥ hosts → prefixo
│   ├── bloco = 2^h
│   └── começa no broadcast anterior + 1
└── Ponto-a-ponto = /30
```

---
---

# Tópico 6 — NAT (Network Address Translation)

## 🟢 Nível Iniciante — o que é NAT e por que ele existe

Lembra que os IPs privados (`192.168.x.x`, `10.x.x.x`...) **não funcionam na internet**? Então como o seu celular, com IP privado, acessa o YouTube?

A resposta é **NAT** (*Tradução de Endereços de Rede*). O NAT é feito normalmente pelo **roteador** e funciona como um **tradutor/porteiro**: ele troca o IP privado (interno) pelo IP público (externo) na saída, e faz o caminho inverso na volta.

> 🧩 **Analogia do porteiro:** num prédio, todas as cartas saem com o **endereço do prédio** (IP público), não com o número de cada apartamento (IP privado). Quando chega resposta, o **porteiro** (NAT) sabe para qual apartamento entregar. O mundo lá fora só enxerga **um endereço**: o do prédio.

Isso resolve dois problemas de uma vez:
1. **Economia de IPs públicos:** uma casa inteira com 10 dispositivos usa **1 só** IP público.
2. **Segurança básica:** de fora, ninguém vê os IPs internos diretamente.

## 🟡 Nível Intermediário — os três tipos de NAT

### 1. NAT Estático (1:1)
Mapeia **um** IP privado para **um** IP público, de forma fixa e permanente.
```
192.168.1.10  ←→  200.150.10.5   (sempre esse par)
```
**Uso:** quando um servidor interno (ex.: um site, um e-mail) precisa estar **sempre acessível** de fora no mesmo endereço público.

### 2. NAT Dinâmico (pool)
Mapeia IPs privados para IPs públicos tirados de um **conjunto (pool)** de endereços públicos disponíveis. A associação é temporária — quem chega primeiro pega um IP livre do pool.
```
Privados (vários)  ←→  Pool de públicos: 200.150.10.1 a 200.150.10.10
```
**Limitação:** se o pool tem 10 públicos, só **10 dispositivos** podem acessar a internet ao mesmo tempo.

### 3. PAT — *Port Address Translation* (NAT Overload)
É o tipo **mais usado no mundo** (é o que tem na sua casa). Vários IPs privados compartilham **um único IP público**, e o NAT diferencia cada conexão usando o **número da porta**.

```
192.168.1.10:50001  →  200.150.10.5:50001
192.168.1.11:50002  →  200.150.10.5:50002
192.168.1.12:50003  →  200.150.10.5:50003
   (mesmo IP público, portas diferentes)
```

> 🔑 **A "mágica" do PAT:** como cada conexão usa uma **porta** diferente, o roteador monta uma tabela ligando "porta ↔ dispositivo interno". Assim, **centenas de dispositivos** usam **um só** IP público. Por isso a internet doméstica funciona com apenas 1 IP público por casa.

## 🔴 Nível Avançado — a tabela de tradução e a terminologia

O coração do NAT é a **tabela de tradução** (NAT table) mantida pelo roteador. Ela registra cada sessão. A terminologia da Cisco (cai em prova de certificação/acadêmica):

| Termo | Significado |
|---|---|
| **Inside Local** | IP privado do dispositivo na rede interna |
| **Inside Global** | IP público que representa esse dispositivo para o mundo |
| **Outside Global** | IP público real do destino (ex.: servidor do YouTube) |
| **Outside Local** | Como o destino externo aparece para a rede interna |

**Fluxo de um pacote saindo (PAT):**
1. PC interno (`192.168.1.10:50001`) manda pacote para o YouTube.
2. Roteador troca o IP/porta de origem por `IPpúblico:portaX` e **anota** na tabela.
3. YouTube responde para `IPpúblico:portaX`.
4. Roteador consulta a tabela, vê que portaX = `192.168.1.10:50001` e entrega ao PC certo.

**Limitações e considerações do NAT:**
- Quebra a conectividade **fim-a-fim** (o destino não vê o IP real de origem).
- Pode complicar protocolos que carregam IPs **dentro** do payload (VoIP/SIP, FTP ativo) — exigem *ALGs* (Application Layer Gateways).
- O **IPv6**, por ter endereços de sobra, foi pensado para **não precisar** de NAT (cada dispositivo pode ter IP público próprio).

## 🛠️ Exemplo prático (configuração conceitual em roteador Cisco)

```
! Define interfaces interna e externa
interface Gig0/0
 ip nat inside
interface Gig0/1
 ip nat outside

! PAT (overload): traduz a rede interna para o IP da interface externa
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 interface Gig0/1 overload
```
A palavra-chave **`overload`** é justamente o que ativa o **PAT**.

## 🧩 Analogias
- **NAT estático** = uma linha telefônica direta e fixa (ramal exclusivo).
- **NAT dinâmico** = um estacionamento com 10 vagas: cabe no máximo 10 carros simultâneos.
- **PAT** = um call center com **um número 0800**, onde cada atendente é um "ramal" (porta) diferente — milhares de pessoas ligam para o mesmo número.

## ✏️ Exercícios resolvidos

**1) Uma empresa tem 200 PCs internos e apenas 1 IP público. Qual NAT usar?**
- Estático (1:1) precisaria de 200 públicos → impossível.
- Dinâmico com pool de 1 → só 1 PC por vez → inviável.
- **PAT (overload):** os 200 compartilham 1 público via portas. ✔️ **Resposta: PAT.**

**2) Por que um servidor web público interno costuma usar NAT estático?**
- Porque ele precisa ser **sempre encontrável no mesmo endereço público**. Um mapeamento fixo 1:1 garante isso. (Com PAT/dinâmico o endereço/porta poderia variar.)

## 📝 Exercícios propostos
1. Diferencie, em uma frase cada, NAT estático, dinâmico e PAT.
2. O que o PAT usa para diferenciar conexões que saem pelo mesmo IP público?
3. Por que o IPv6 "dispensa" o NAT?
4. Cite um problema/limitação que o NAT introduz.

> **Gabarito:** **(1)** Estático = mapeamento fixo 1:1; Dinâmico = mapeia para um pool temporário; PAT = vários privados em 1 público usando portas. **(2)** O número da **porta** (e a tabela de tradução). **(3)** Porque há endereços de sobra — cada dispositivo pode ter IP público próprio. **(4)** Quebra a conectividade fim-a-fim / complica protocolos que carregam IP no payload (ex.: VoIP, FTP ativo).

## ⚡ Resumo relâmpago
- NAT traduz IP privado ↔ público (feito no roteador).
- **Estático** (1:1) · **Dinâmico** (pool) · **PAT/overload** (muitos:1 via portas — o mais comum).
- PAT diferencia conexões pela **porta**.
- IPv6 foi feito para dispensar NAT.

## 🎯 Dicas de prova
- "Muitos dispositivos, 1 IP público" → resposta é quase sempre **PAT**.
- Lembre da palavra **`overload`** = PAT.
- Servidor sempre acessível de fora → **NAT estático**.

## 🚫 Erros comuns
- Trocar PAT por NAT dinâmico (PAT usa **portas**; dinâmico usa um **pool de IPs**).
- Achar que NAT "criptografa" — ele só **traduz** (a segurança que oferece é só ocultar os IPs internos).

## 🧠 Mapa mental (texto)
```
NAT (traduz privado ↔ público)
├── Estático: 1:1 fixo (servidores)
├── Dinâmico: pool temporário (limite = nº de públicos)
├── PAT/Overload: muitos:1 via PORTAS (o mais usado)
└── IPv6: dispensa NAT (IPs de sobra)
```

---
---

# Tópico 7 — Simuladores de Redes e Virtualização

## 🟢 Nível Iniciante — por que simular uma rede?

Montar uma rede de verdade custa caro: roteadores, switches, cabos, servidores... Para **estudar e testar** sem gastar nada (e sem medo de quebrar a rede real), usamos **simuladores** e **virtualização**. Eles permitem criar redes inteiras **dentro do computador**.

> 🧩 **Analogia:** é como um **simulador de voo**. O piloto treina decolagens, pousos e emergências **sem o risco e o custo** de um avião real. Quando erra, é só reiniciar.

## 🟡 Nível Intermediário — as ferramentas mais comuns

### Cisco Packet Tracer
- Ferramenta **educacional** da Cisco, leve e gratuita (para estudantes).
- Ideal para **aprender o básico**: montar topologias, configurar roteadores/switches, testar IP, VLANs, rotas.
- **Importante:** ele *simula* — recria o comportamento de forma aproximada, não roda o sistema operacional real dos equipamentos.

### GNS3 (Graphical Network Simulator 3)
- Ferramenta **mais avançada e profissional**, gratuita e open source.
- Faz **emulação**: roda as **imagens reais** dos sistemas operacionais dos roteadores (IOS Cisco, etc.) e integra com máquinas virtuais.
- Mais pesado, mais realista — usado para **certificações e laboratórios profissionais**.

| Critério | Packet Tracer | GNS3 |
|---|---|---|
| Tipo | Simulação | Emulação (roda SO real) |
| Público | Iniciante/educacional | Avançado/profissional |
| Realismo | Aproximado | Alto |
| Peso | Leve | Pesado (exige mais hardware) |
| Custo | Gratuito (estudantes) | Gratuito (open source) |

> Outras ferramentas que podem aparecer: **EVE-NG** (emulação profissional), **Cisco CML**, **Mininet** (redes SDN).

## 🔴 Nível Avançado — virtualização e a diferença-chave

### O que é virtualização
**Virtualização** é a técnica de criar versões **virtuais** (de software) de recursos que seriam físicos: computadores inteiros (**máquinas virtuais — VMs**), redes, armazenamento.

- Um software chamado **hypervisor** (ex.: VirtualBox, VMware, Hyper-V, KVM) divide os recursos de **uma** máquina física entre **várias** VMs, cada uma com seu próprio sistema operacional.
- Cada VM "pensa" que é um computador real e independente.

**Tipos de hypervisor:**
- **Tipo 1 (bare-metal):** roda direto sobre o hardware (ex.: VMware ESXi, Hyper-V, KVM). Mais eficiente; usado em servidores/data centers.
- **Tipo 2 (hosted):** roda **sobre** um sistema operacional já instalado (ex.: VirtualBox, VMware Workstation). Mais simples; usado em desktops para estudo.

### Simulação × Emulação × Virtualização (a pergunta de prova)

| Conceito | O que faz | Exemplo |
|---|---|---|
| **Simulação** | **Imita o comportamento** de um sistema com um modelo aproximado. Não executa o software/SO real. | Packet Tracer |
| **Emulação** | **Reproduz fielmente** o hardware/SO, executando o **software real** original. | GNS3 rodando IOS real |
| **Virtualização** | Cria **máquinas reais virtuais** que rodam SOs completos, compartilhando um hardware físico. | VirtualBox, VMware, ESXi |

> 🔑 **Resumo da diferença:** *simular* é **fingir** o comportamento (modelo aproximado). *Emular/virtualizar* é **rodar o sistema de verdade** num ambiente virtual. Packet Tracer **simula**; GNS3 **emula**; VirtualBox/VMware **virtualizam**.

## 🛠️ Exemplos de uso prático
- **Estudar para prova/CCNA:** montar topologias no Packet Tracer e praticar configuração de IP, sub-redes (VLSM!), rotas e NAT.
- **Testar um cenário complexo** com firewall + servidores Linux: GNS3 integrando VMs.
- **Rodar um servidor Linux no seu Windows** sem formatar nada: criar uma VM no VirtualBox.
- **Laboratório de segurança isolado** (testar malware/ataques sem risco): VMs em rede virtual fechada (*sandbox*).

## 🧩 Analogias
- **Virtualização** = um prédio (hardware físico) com vários apartamentos (VMs), cada um com sua família e mobília (SO próprio), todos dividindo a mesma estrutura.
- **Simulação vs emulação** = um **ator imitando** um sotaque (simulação) versus uma **pessoa nativa** falando de verdade (emulação).

## ✏️ Exercícios resolvidos

**1) Você quer treinar configuração básica de switches Cisco, com pouco hardware. Qual ferramenta?**
- **Packet Tracer** — leve, educacional e suficiente para o básico.

**2) Qual a diferença essencial entre Packet Tracer e GNS3?**
- Packet Tracer **simula** (modelo aproximado, não roda o IOS real); GNS3 **emula** (roda a imagem real do sistema operacional do equipamento), sendo mais realista e pesado.

## 📝 Exercícios propostos
1. Defina, com suas palavras: simulação, emulação e virtualização.
2. O que é um hypervisor? Cite a diferença entre tipo 1 e tipo 2.
3. Para um laboratório profissional com imagens reais de roteadores, qual ferramenta é mais indicada?
4. Cite uma vantagem prática de virtualizar para um estudante.

> **Gabarito:** **(1)** Simulação = imita comportamento (modelo); emulação = roda o software/SO real fielmente; virtualização = cria VMs com SO completo sobre um hardware. **(2)** Hypervisor = software que cria/gerencia VMs. Tipo 1 roda direto no hardware (data center); tipo 2 roda sobre um SO host (desktop). **(3)** GNS3 (ou EVE-NG). **(4)** Testar/aprender sem custo e sem risco de danificar o sistema real (basta recriar a VM).

## ⚡ Resumo relâmpago
- Simuladores/virtualização = montar redes no PC, de graça e sem risco.
- **Packet Tracer** = simulação, educacional, leve. **GNS3** = emulação, profissional, pesado.
- **Virtualização** = VMs rodando SOs completos via **hypervisor** (tipo 1 bare-metal / tipo 2 hosted).
- Diferença-chave: **simular = imitar**; **emular/virtualizar = rodar de verdade**.

## 🎯 Dicas de prova
- Memorize a tripla: **Packet Tracer = simula / GNS3 = emula / VirtualBox = virtualiza**.
- Tipo 1 = direto no hardware; Tipo 2 = sobre um SO.

## 🚫 Erros comuns
- Dizer que Packet Tracer "roda o IOS real" — ele **simula**.
- Confundir emulação com virtualização (emular foca em reproduzir um sistema/hardware específico; virtualizar foca em criar máquinas completas compartilhando hardware).

## 🧠 Mapa mental (texto)
```
SIMULAÇÃO & VIRTUALIZAÇÃO
├── Por quê? Treinar sem custo/risco
├── Ferramentas
│   ├── Packet Tracer → SIMULA (leve, educacional)
│   └── GNS3 → EMULA (pesado, profissional)
├── Virtualização → VMs via hypervisor
│   ├── Tipo 1: bare-metal (ESXi, Hyper-V, KVM)
│   └── Tipo 2: hosted (VirtualBox, VMware WS)
└── Simular = imitar | Emular/Virtualizar = rodar de verdade
```

---
---

# Tópico 8 — Técnicas Básicas de Mitigação de Ataques

## 🟢 Nível Iniciante — o que é um ataque de rede?

Um **ataque de rede** é qualquer tentativa de **prejudicar, invadir ou roubar dados** de uma rede ou de seus usuários. Quem faz isso quer, por exemplo: derrubar um site, roubar senhas, espionar dados ou se passar por outra pessoa.

**Mitigar** um ataque significa **reduzir o risco e o impacto** dele — não dá para ficar 100% imune, mas dá para se proteger bastante com boas práticas.

> 🧩 **Analogia:** proteger uma rede é como proteger uma casa. Você não consegue garantir que nenhum ladrão jamais tentará entrar, mas você pode colocar **fechaduras, alarme, câmeras e muros** (camadas de segurança) para tornar a invasão muito difícil. Isso é mitigação.

## 🟡 Nível Intermediário — os principais tipos de ataque

### DDoS (Distributed Denial of Service)
- **O que é:** sobrecarregar um servidor/site com uma **enxurrada de requisições** vindas de **milhares de máquinas** ao mesmo tempo, até ele travar e ficar indisponível.
- **Objetivo:** **negar o serviço** aos usuários legítimos (tirar o site do ar).
- **Detalhe:** "Distributed" = distribuído, vem de muitas fontes (geralmente uma *botnet* — rede de máquinas zumbis infectadas).

> 🧩 *Analogia:* milhares de pessoas falsas ligando para uma pizzaria ao mesmo tempo — quem realmente quer pedir pizza nunca consegue completar a ligação.

### Phishing
- **O que é:** **enganar** a vítima para que ela **entregue dados** (senha, cartão) ou clique em algo malicioso, geralmente por **e-mail/mensagem falsa** que imita uma empresa confiável (banco, loja).
- **Objetivo:** roubar credenciais/dados por **engenharia social** (manipular a pessoa, não a máquina).

> 🧩 *Analogia:* alguém se vestindo de funcionário do banco e pedindo sua senha "para confirmar seu cadastro".

### Spoofing
- **O que é:** **falsificar a identidade** de origem para se passar por outra pessoa/dispositivo confiável. Tipos comuns:
  - **IP spoofing:** forjar o IP de origem de um pacote.
  - **ARP spoofing:** enganar a rede local para interceptar tráfego (man-in-the-middle).
  - **E-mail/DNS spoofing:** falsificar remetente ou redirecionar domínios.
- **Objetivo:** enganar sistemas que confiam na identidade de origem.

> 🧩 *Analogia:* mandar uma carta com o **remetente falsificado** de uma pessoa de confiança.

## 🔴 Nível Avançado — boas práticas, hardening e controle de acesso

### Hardening básico (endurecimento)
**Hardening** é o processo de **reduzir a superfície de ataque** de um sistema, removendo o que é desnecessário e reforçando o que fica. Práticas básicas:

- **Atualizar** sistemas e softwares (corrigir vulnerabilidades conhecidas — *patches*).
- **Desativar serviços e portas** que não são usados (cada serviço aberto é uma porta de entrada).
- **Remover/renomear contas padrão** e senhas default (ex.: admin/admin).
- **Senhas fortes** e, idealmente, **MFA** (autenticação multifator).
- **Princípio do menor privilégio:** cada usuário/serviço tem **só as permissões que precisa**, nada além.
- **Backups** regulares e testados (defesa contra ransomware).
- **Criptografia** de dados sensíveis (em trânsito com TLS/HTTPS e em repouso).
- **Logs e monitoramento** (para detectar atividade suspeita).
- **Segmentação de rede** (separar setores em VLANs/sub-redes, para um ataque não se espalhar).

### Controle de acesso
Garantir que **só pessoas/dispositivos autorizados** acessem cada recurso. Conceitos-chave:
- **AAA — Authentication, Authorization, Accounting:**
  - *Autenticação:* provar quem você é (senha, token, biometria).
  - *Autorização:* o que você pode fazer depois de autenticado.
  - *Contabilização (accounting):* registrar o que foi feito.
- **ACLs (Access Control Lists):** regras que permitem/bloqueiam tráfego por IP, porta, protocolo (em roteadores/switches).
- **Defesa em profundidade (defense in depth):** **várias camadas** de proteção, para que, se uma falhar, as outras ainda protejam.

### Mitigações específicas (resumo)
| Ataque | Como mitigar (básico) |
|---|---|
| **DDoS** | Filtragem de tráfego, *rate limiting*, serviços anti-DDoS (ex.: CDN/scrubbing), firewalls, redundância |
| **Phishing** | Educação dos usuários, filtros de e-mail/anti-spam, MFA, verificação de remetente (SPF/DKIM/DMARC) |
| **Spoofing** | Filtragem de pacotes (anti-spoofing nos roteadores), autenticação, criptografia, inspeção ARP dinâmica |

## 🛠️ Exemplo prático
Uma empresa sofre tentativas de phishing por e-mail. Mitigações em camadas:
1. **Técnica:** ativar filtro anti-spam e autenticação de e-mail (SPF/DKIM/DMARC) para barrar remetentes falsos.
2. **Humana:** treinar funcionários a desconfiar de links e checar o endereço real do remetente.
3. **Contenção:** exigir **MFA**, para que uma senha roubada sozinha não baste para invadir.

## 🧩 Analogia geral
- **Defesa em profundidade** = um castelo medieval: muralha + fosso + portão + guardas + torre. O invasor teria que vencer **todas** as camadas.

## ✏️ Exercícios resolvidos

**1) Um site fica fora do ar por receber milhões de acessos falsos simultâneos de várias origens. Que ataque é esse e como mitigar?**
- É um **DDoS**. Mitigação: serviços anti-DDoS/CDN, *rate limiting*, filtragem e redundância de infraestrutura.

**2) Diferencie phishing de spoofing.**
- **Phishing** manipula a **pessoa** (engenharia social) para entregar dados. **Spoofing** falsifica a **identidade de origem** (IP, e-mail, ARP) para enganar **sistemas**. (Podem ser combinados: um e-mail de phishing pode usar spoofing do remetente.)

## 📝 Exercícios propostos
1. O que significa "mitigar" um ataque?
2. Cite 4 práticas de hardening básico.
3. Explique o princípio do **menor privilégio**.
4. O que é **defesa em profundidade**?
5. Qual mitigação ajuda mesmo que a senha do usuário seja roubada?

> **Gabarito:** **(1)** Reduzir a probabilidade e o impacto de um ataque. **(2)** (ex.) atualizar sistemas, desativar serviços/portas inúteis, senhas fortes + MFA, menor privilégio, backups, criptografia. **(3)** Dar a cada usuário/serviço **apenas** as permissões estritamente necessárias. **(4)** Usar **várias camadas** de segurança independentes. **(5)** **MFA** (autenticação multifator).

## ⚡ Resumo relâmpago
- Ataques comuns: **DDoS** (indisponibilidade), **Phishing** (engenharia social), **Spoofing** (falsificar identidade).
- **Hardening** = reduzir superfície de ataque (atualizar, desativar serviços, senhas fortes, menor privilégio...).
- **Controle de acesso** = AAA + ACLs.
- **Defesa em profundidade** = camadas.

## 🎯 Dicas de prova
- DDoS = **disponibilidade**; Phishing = **engano da pessoa**; Spoofing = **identidade falsa**.
- "Várias camadas de proteção" = defesa em profundidade.
- "Só as permissões necessárias" = menor privilégio.

## 🚫 Erros comuns
- Confundir DDoS (muitas origens, derrubar serviço) com simples lentidão.
- Achar que phishing explora a máquina — ele explora a **pessoa**.
- Tratar segurança como **uma** medida só (o correto é em camadas).

## 🧠 Mapa mental (texto)
```
MITIGAÇÃO DE ATAQUES
├── Ataques: DDoS · Phishing · Spoofing
├── Hardening: atualizar · fechar portas · senha forte/MFA · menor privilégio · backup · criptografia
├── Controle de acesso: AAA · ACLs
└── Princípio-mestre: DEFESA EM PROFUNDIDADE (camadas)
```

---
---

# Tópico 9 — Firewall e Regras CLI

## 🟢 Nível Iniciante — o que é um firewall?

**Firewall** (literalmente "parede de fogo") é um sistema que **controla o que entra e o que sai** de uma rede, deixando passar o tráfego permitido e **bloqueando** o proibido. Ele fica entre a sua rede e o mundo externo (ou entre setores internos).

> 🧩 **Analogia:** o firewall é o **segurança/porteiro** de uma balada. Ele tem uma **lista de regras**: quem está na lista entra (ACCEPT), quem não está fica de fora (DROP). Ele revista todo mundo na porta.

## 🟡 Nível Intermediário — tipos de firewall e os três fluxos

### Tipos de firewall
| Tipo | Como funciona |
|---|---|
| **Filtro de pacotes (stateless)** | Analisa cada pacote isoladamente por IP/porta/protocolo. Simples e rápido, mas "sem memória". |
| **Stateful (com estado)** | Acompanha o **estado das conexões** (sabe se um pacote pertence a uma conexão já estabelecida). Mais inteligente e seguro. |
| **Proxy / Application Gateway** | Atua na **camada de aplicação**, intermediando a conexão (analisa o conteúdo, ex.: HTTP). |
| **NGFW (Next-Generation Firewall)** | Combina filtragem + inspeção profunda + IPS + identidade de usuário + reconhecimento de aplicação. |

### Os três "caminhos" (chains) do tráfego
Em firewalls Linux (iptables/netfilter), o tráfego passa por **cadeias** (chains). As três principais:

| Chain | Quando se aplica | Analogia |
|---|---|---|
| **INPUT** | Tráfego **destinado à própria máquina** (entrando) | Cartas chegando **para você** |
| **OUTPUT** | Tráfego **gerado pela própria máquina** (saindo) | Cartas que **você envia** |
| **FORWARD** | Tráfego que **passa pela máquina** rumo a outro destino (roteamento) | Cartas que você **só repassa** para o vizinho |

> 🔑 INPUT e OUTPUT são sobre tráfego **da/para a própria máquina**. FORWARD é tráfego que apenas **atravessa** a máquina (quando ela age como roteador/firewall entre redes).

### Ações (targets) básicas
- **ACCEPT** → permite o pacote.
- **DROP** → descarta silenciosamente (sem avisar a origem — "ignora").
- **REJECT** → recusa e **avisa** a origem (envia mensagem de erro).

### Políticas e estratégia
Toda chain tem uma **política padrão** — o que fazer com o que **nenhuma regra** tratou. A prática segura é:
> **Default DROP** ("nego tudo por padrão") e depois **abrir só o necessário** (whitelist). É o princípio do menor privilégio aplicado ao firewall.

## 🔴 Nível Avançado — sintaxe do iptables

Estrutura geral de um comando iptables:
```
iptables [-t tabela] AÇÃO_NA_CHAIN  CONDIÇÕES  -j ALVO
```

**Principais flags:**
| Flag | Significado |
|---|---|
| `-A <chain>` | **Append**: adiciona a regra no fim da chain |
| `-I <chain>` | **Insert**: insere no topo (prioridade) |
| `-D <chain>` | Deleta uma regra |
| `-P <chain> <alvo>` | Define a **política padrão** da chain |
| `-p <proto>` | Protocolo (tcp, udp, icmp) |
| `-s <IP>` | IP/rede de **origem** (source) |
| `-d <IP>` | IP/rede de **destino** (destination) |
| `--dport <n>` | Porta de **destino** |
| `--sport <n>` | Porta de **origem** |
| `-j <alvo>` | **Jump**: ação (ACCEPT, DROP, REJECT) |
| `-m state --state ...` | Casa pelo **estado** da conexão (stateful) |
| `-L` | Lista as regras atuais |

### Exemplos de regras (comentados)

**1) Política padrão: negar tudo na entrada e no repasse, permitir saída.**
```bash
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT
```

**2) Permitir o loopback (essencial — serviços locais usam 127.0.0.1).**
```bash
iptables -A INPUT -i lo -j ACCEPT
```

**3) Permitir conexões já estabelecidas/relacionadas (stateful — deixa as respostas voltarem).**
```bash
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
```

**4) Permitir SSH (porta 22/TCP) de qualquer origem.**
```bash
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

**5) Permitir HTTP e HTTPS (portas 80 e 443).**
```bash
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```

**6) Bloquear todo tráfego vindo de um IP específico.**
```bash
iptables -A INPUT -s 203.0.113.50 -j DROP
```

**7) Permitir ping (ICMP echo-request).**
```bash
iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT
```

**8) Listar as regras atuais.**
```bash
iptables -L -v -n
```

> ⚠️ **Ordem importa!** O iptables avalia as regras **de cima para baixo** e **para na primeira que casar**. Por isso a regra "permitir estabelecidas" costuma vir **logo no início**, e regras específicas vêm antes de regras gerais.

> 📝 **Nota:** sistemas modernos usam **nftables** (sucessor do iptables) e front-ends como **firewalld** (Red Hat/Fedora) e **ufw** (*Uncomplicated Firewall*, Ubuntu — ex.: `ufw allow 22`). A lógica de chains/ações é a mesma; muda a sintaxe.

## 🛠️ Exemplo prático — um firewall mínimo e seguro
```bash
# 1. Zera regras existentes
iptables -F

# 2. Política padrão restritiva
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# 3. Libera loopback e conexões já estabelecidas
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# 4. Abre só os serviços necessários (ex.: SSH e HTTPS)
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```
Leitura: "**negue tudo que entra**, exceto loopback, respostas de conexões que eu iniciei, SSH e HTTPS".

## 🧩 Analogias
- **Chains** = portões diferentes: INPUT (entrada de visitantes para você), OUTPUT (sua saída), FORWARD (passagem de quem só está de passagem).
- **DROP vs REJECT** = DROP é o segurança que **finge que você não existe** (silêncio); REJECT é o que diz **"você não pode entrar"** (resposta).
- **Default DROP** = porta trancada por padrão; você só abre exceções conscientes.

## ✏️ Exercícios resolvidos

**1) Escreva uma regra que bloqueie todo acesso à porta 23 (Telnet) que chega na máquina.**
```bash
iptables -A INPUT -p tcp --dport 23 -j DROP
```
*(Bloquear Telnet é boa prática — é um protocolo inseguro, sem criptografia.)*

**2) Qual a diferença entre DROP e REJECT?**
- **DROP** descarta o pacote **sem responder** (a origem fica no escuro, parece que o host nem existe). **REJECT** descarta **e envia uma mensagem de erro** avisando que foi recusado.

**3) Em que chain você trataria o tráfego que o seu roteador Linux apenas repassa entre a LAN e a internet?**
- **FORWARD** (é tráfego que atravessa a máquina, não é destinado a ela).

## 📝 Exercícios propostos
1. O que faz a política `iptables -P INPUT DROP`?
2. Diferencie as chains INPUT, OUTPUT e FORWARD.
3. Escreva uma regra que permita HTTP (porta 80/TCP) de qualquer origem.
4. Por que liberar `ESTABLISHED,RELATED` é importante num firewall com default DROP?
5. Por que a **ordem** das regras no iptables importa?

> **Gabarito:** **(1)** Define que, por padrão, **todo** pacote que entra para a máquina e não casar com nenhuma regra será **descartado**. **(2)** INPUT = entra para a própria máquina; OUTPUT = sai da própria máquina; FORWARD = atravessa a máquina rumo a outro destino. **(3)** `iptables -A INPUT -p tcp --dport 80 -j ACCEPT`. **(4)** Para que as **respostas** do tráfego que você mesmo iniciou consigam voltar (sem isso, com default DROP, nada funcionaria). **(5)** Porque ele avalia **de cima para baixo** e para na **primeira** regra que casar.

## ⚡ Resumo relâmpago
- Firewall = controla tráfego (permite/bloqueia) por regras.
- Tipos: filtro de pacotes (stateless), **stateful**, proxy, **NGFW**.
- Chains: **INPUT** (para a máquina), **OUTPUT** (da máquina), **FORWARD** (atravessa).
- Ações: **ACCEPT / DROP / REJECT**. Estratégia: **default DROP** + abrir o necessário.
- iptables: `-A chain ... -j ALVO`; ordem importa.

## 🎯 Dicas de prova
- Decore o trio de chains e o que cada uma trata.
- DROP = silêncio; REJECT = avisa.
- "Negar tudo e liberar o necessário" = **default DROP** (postura segura).
- Saiba ler/escrever uma regra simples de iptables (porta + protocolo + ação).

## 🚫 Erros comuns
- Trocar INPUT/OUTPUT com FORWARD.
- Esquecer de liberar **loopback** e **conexões estabelecidas** (firewall "quebra" tudo).
- Pôr uma regra ACCEPT genérica **antes** de regras DROP específicas (a ordem invalida o bloqueio).

## 🧠 Mapa mental (texto)
```
FIREWALL
├── Função: filtrar tráfego (permitir/bloquear)
├── Tipos: stateless · STATEFUL · proxy · NGFW
├── Chains: INPUT (p/ máquina) · OUTPUT (da máquina) · FORWARD (atravessa)
├── Ações: ACCEPT · DROP (silêncio) · REJECT (avisa)
├── Estratégia: DEFAULT DROP + abrir só o necessário
└── iptables: -A chain  -p proto  --dport N  -s IP  -j ALVO  (ordem importa!)
```

---
---

# Tópico 10 — IDS e IPS

## 🟢 Nível Iniciante — o que são?

Se o **firewall** é o porteiro que decide quem entra, o **IDS** e o **IPS** são os **sistemas de alarme e segurança** que ficam de olho no que acontece **dentro** da rede, procurando comportamento suspeito.

- **IDS — Intrusion Detection System** (Sistema de **Detecção** de Intrusão): **observa** o tráfego e **avisa** quando detecta algo suspeito. É um **alarme**: ele dispara um alerta, mas **não bloqueia** sozinho.
- **IPS — Intrusion Prevention System** (Sistema de **Prevenção** de Intrusão): faz o que o IDS faz **e mais**: ele **bloqueia/barra** o ataque automaticamente em tempo real.

> 🧩 **Analogia:** o **IDS** é a **câmera de segurança com alarme** — ela vê o ladrão e toca o alarme, mas não o impede de agir; alguém precisa reagir. O **IPS** é o **segurança armado na porta** — ele vê o ladrão e **já barra** a entrada na hora.

## 🟡 Nível Intermediário — a diferença fundamental

| Característica | **IDS** | **IPS** |
|---|---|---|
| Ação | **Detecta e alerta** | **Detecta e bloqueia** |
| Postura | **Passivo** (só monitora) | **Ativo** (intervém) |
| Posição na rede | **Fora do caminho** (*out-of-band*): recebe uma **cópia** do tráfego (espelhamento/SPAN/TAP) | **No caminho** (*in-line*): o tráfego **passa por dentro** dele |
| Se falhar/cair | A rede continua funcionando (ele só observava) | Pode **interromper** o tráfego (está no meio do caminho) |
| Reação a ataque | Depende de uma resposta posterior (humano/sistema) | Resposta **imediata e automática** |

> 🔑 **A frase que resume tudo:** **IDS detecta; IPS previne (bloqueia).** O IPS é, essencialmente, um IDS **colocado no caminho do tráfego** e com poder de **agir**.

### Onde ficam (NIDS × HIDS)
Tanto IDS quanto IPS podem ser baseados em:
- **Rede (NIDS/NIPS):** monitoram o **tráfego da rede** como um todo (em pontos estratégicos).
- **Host (HIDS/HIPS):** instalados **em uma máquina específica**, monitoram aquele host (arquivos, processos, logs).

## 🔴 Nível Avançado — métodos de detecção e implicações

### Como eles "decidem" o que é ataque

**1. Baseado em assinaturas (signature-based):**
- Compara o tráfego com um **banco de dados de padrões de ataques conhecidos** (assinaturas), como um antivírus.
- ✔️ Muito preciso para ameaças **conhecidas**; poucos falsos positivos.
- ❌ **Não detecta** ataques novos (*zero-day*) que ainda não têm assinatura.

**2. Baseado em anomalias (anomaly-based):**
- Aprende qual é o comportamento **normal** (baseline) da rede e dispara quando algo **foge** desse padrão.
- ✔️ Pode pegar ataques **novos/desconhecidos**.
- ❌ Tende a gerar mais **falsos positivos** (algo legítimo, mas incomum, pode disparar alarme).

**3. Baseado em políticas/heurística:** regras de comportamento definidas pelo administrador.

### Falsos positivos × falsos negativos (conceito de prova)
- **Falso positivo:** o sistema acusa um ataque que **não existe** (alarme falso). Incômodo — no IPS, pode até **bloquear tráfego legítimo**.
- **Falso negativo:** o sistema **deixa passar** um ataque real (não detectou). É o mais **perigoso**.

> ⚖️ **Por que o IPS exige cuidado:** como ele **bloqueia** automaticamente, um **falso positivo** pode derrubar um serviço legítimo. Por isso, às vezes, prefere-se o IDS (alertar) em pontos sensíveis, ou ajusta-se muito bem o IPS antes de deixá-lo bloquear.

### Ferramentas reais
- **Snort** e **Suricata:** ferramentas famosas (open source) que funcionam como **IDS ou IPS** (dependendo do modo de operação — passivo ou in-line).
- **Zeek (Bro):** focado em análise/monitoramento de rede.
- Soluções comerciais costumam vir integradas em **NGFWs**.

## 🛠️ Exemplos práticos / casos de uso
- **IDS:** uma empresa quer **monitorar e investigar** o tráfego sem risco de bloquear nada por engano → coloca um **NIDS** recebendo uma cópia espelhada do tráfego do switch, gerando alertas para a equipe de segurança (SOC).
- **IPS:** um e-commerce quer **barrar automaticamente** tentativas de exploração conhecidas (ex.: SQL injection, exploits) antes que cheguem ao servidor → coloca um **IPS in-line** na borda.
- **Caso combinado:** muitas redes usam **firewall + IPS + IDS** juntos (defesa em profundidade): firewall filtra o óbvio, IPS bloqueia ataques conhecidos no caminho, IDS monitora e alimenta a investigação.

## 🧩 Analogias
- **Assinatura vs anomalia** = reconhecer um criminoso pela **ficha/foto** (assinatura) versus notar alguém agindo de forma **estranha** mesmo sem ficha (anomalia).
- **Falso negativo** = o alarme que **não tocou** quando o ladrão entrou (o pior cenário).

## ✏️ Exercícios resolvidos

**1) Qual a diferença essencial entre IDS e IPS?**
- O **IDS** apenas **detecta e alerta** (passivo, fora do caminho); o **IPS** **detecta e bloqueia** o ataque automaticamente (ativo, no caminho do tráfego).

**2) Uma empresa quer um sistema que **interrompa** ataques conhecidos em tempo real, na borda da rede. IDS ou IPS?**
- **IPS** (in-line), pois ele **age/bloqueia**, não só alerta.

**3) Por que a detecção por assinatura não pega ataques zero-day?**
- Porque zero-day são ataques **novos**, ainda **sem assinatura** cadastrada no banco de dados. Para esses, a detecção por **anomalia** tem mais chance.

## 📝 Exercícios propostos
1. Defina IDS e IPS em uma frase cada.
2. Qual deles fica **in-line** e qual fica **out-of-band**? Por quê?
3. Diferencie detecção por **assinatura** e por **anomalia**, com uma vantagem e uma desvantagem de cada.
4. O que é um **falso positivo** e por que ele é especialmente problemático em um IPS?
5. Cite uma ferramenta que pode atuar como IDS ou IPS.

> **Gabarito:** **(1)** IDS detecta e alerta; IPS detecta e bloqueia. **(2)** IPS = in-line (precisa estar no caminho para bloquear); IDS = out-of-band (recebe cópia, só monitora). **(3)** Assinatura: precisa (poucos falsos positivos) para ameaças conhecidas, mas não pega zero-day. Anomalia: pega ameaças novas, mas gera mais falsos positivos. **(4)** É um alarme falso (acusa ataque inexistente); no IPS, pode **bloquear tráfego legítimo**, derrubando serviços. **(5)** Snort (ou Suricata).

## ⚡ Resumo relâmpago
- **IDS = detecta + alerta** (passivo, out-of-band). **IPS = detecta + bloqueia** (ativo, in-line).
- Podem ser por **rede (N)** ou **host (H)**: NIDS/HIDS, NIPS/HIPS.
- Detecção por **assinatura** (conhecidos) ou **anomalia** (novos, mais falsos positivos).
- **Falso positivo** = alarme falso; **falso negativo** = ataque que passou (pior).
- Ferramentas: **Snort, Suricata**.

## 🎯 Dicas de prova
- Mnemônico: **I-D-S = Detecta** / **I-P-S = Previne (bloqueia)**.
- In-line → IPS (está no caminho). Cópia/espelho → IDS.
- Zero-day → detecção por **anomalia**.

## 🚫 Erros comuns
- Achar que o IDS bloqueia (ele só **alerta**).
- Confundir falso positivo (alarme falso) com falso negativo (ataque não detectado).
- Esquecer que IDS/IPS **complementam** o firewall (não o substituem).

## 🧠 Mapa mental (texto)
```
IDS & IPS
├── IDS: DETECTA + alerta (passivo, out-of-band, cópia do tráfego)
├── IPS: DETECTA + BLOQUEIA (ativo, in-line, no caminho)
├── Localização: NIDS/NIPS (rede) · HIDS/HIPS (host)
├── Detecção: assinatura (conhecidos) · anomalia (novos)
├── Erros: falso positivo (alarme falso) · falso negativo (passou — pior)
└── Ferramentas: Snort · Suricata
```

---
---

# Apêndice A — Tabela Mestra de Potências de 2

Decore (ou tenha à mão) — é a "tabuada" das redes:

| Expoente | 2ⁿ | | Expoente | 2ⁿ |
|---|---|---|---|---|
| 2⁰ | 1 | | 2⁸ | 256 |
| 2¹ | 2 | | 2⁹ | 512 |
| 2² | 4 | | 2¹⁰ | 1.024 |
| 2³ | 8 | | 2¹¹ | 2.048 |
| 2⁴ | 16 | | 2¹² | 4.096 |
| 2⁵ | 32 | | 2¹³ | 8.192 |
| 2⁶ | 64 | | 2¹⁴ | 16.384 |
| 2⁷ | 128 | | 2¹⁶ | 65.536 |

**Pesos dos bits em um octeto (a régua sagrada):**
```
128   64   32   16    8    4    2    1
```

---

# Apêndice B — Tabela Mestra de Máscaras / CIDR

| CIDR | Máscara decimal | Bits host | Hosts utilizáveis (2ʰ−2) |
|---|---|---|---|
| /8  | 255.0.0.0 | 24 | 16.777.214 |
| /16 | 255.255.0.0 | 16 | 65.534 |
| /17 | 255.255.128.0 | 15 | 32.766 |
| /18 | 255.255.192.0 | 14 | 16.382 |
| /19 | 255.255.224.0 | 13 | 8.190 |
| /20 | 255.255.240.0 | 12 | 4.094 |
| /21 | 255.255.248.0 | 11 | 2.046 |
| /22 | 255.255.252.0 | 10 | 1.022 |
| /23 | 255.255.254.0 | 9 | 510 |
| /24 | 255.255.255.0 | 8 | 254 |
| /25 | 255.255.255.128 | 7 | 126 |
| /26 | 255.255.255.192 | 6 | 62 |
| /27 | 255.255.255.224 | 5 | 30 |
| /28 | 255.255.255.240 | 4 | 14 |
| /29 | 255.255.255.248 | 3 | 6 |
| /30 | 255.255.255.252 | 2 | 2 |
| /31 | 255.255.255.254 | 1 | 0* |
| /32 | 255.255.255.255 | 0 | 1** |

\* /31 é usado em links ponto-a-ponto (RFC 3021), com 2 endereços e sem broadcast.
\** /32 representa **um único host** (rota de host).

**Valores válidos de máscara em um octeto:** `0, 128, 192, 224, 240, 248, 252, 254, 255`.

**Tamanho do bloco:** `256 − valor do octeto`.

---
---

# Apêndice C — Simulado Final (com gabarito comentado)

> Faça **sem olhar** as respostas. Depois confira. Tente justificar cada uma.

**1.** Classifique `192.168.50.10`: classe, público ou privado, e máscara padrão.

**2.** Quantos endereços (total) o IPv4 oferece e por quê (em bits)?

**3.** Abrevie ao máximo: `2001:0db8:0000:0000:0000:0000:0000:00a1`.

**4.** O IPv6 tem broadcast? O que ele usa no lugar?

**5.** Para `10.0.0.0`, com máscara `/26`, calcule a **2ª sub-rede**: rede, faixa de hosts e broadcast.

**6.** Uma rede precisa de **500 hosts**. Qual o menor prefixo (maior /n) adequado?

**7. (VLSM)** Divida `192.168.0.0/24` para: A (120 hosts), B (50 hosts), C (25 hosts), D (link /30). Monte a tabela.

**8.** Uma casa com 8 dispositivos acessa a internet por **1 IP público**. Que tipo de NAT é esse? O que ele usa para diferenciar as conexões?

**9.** Qual a diferença entre **Packet Tracer** e **GNS3**?

**10.** Diferencie **DDoS**, **phishing** e **spoofing** (uma frase cada).

**11.** Em iptables, o que faz: `iptables -A INPUT -p tcp --dport 22 -j ACCEPT`?

**12.** Qual a diferença entre **DROP** e **REJECT**?

**13.** Qual a diferença central entre **IDS** e **IPS**? Qual fica *in-line*?

**14.** O que é um **falso negativo** e por que é perigoso?

---

## ✅ Gabarito comentado

**1.** Primeiro octeto 192 → **Classe C**; faixa 192.168 → **privado**; máscara padrão **255.255.255.0 (/24)**.

**2.** **2³² = 4.294.967.296** (≈ 4,3 bilhões), porque o endereço tem **32 bits** e cada bit dobra as combinações.

**3.** Regra 1 (tira zeros à esquerda) + Regra 2 (`::` para a sequência de zeros): **`2001:db8::a1`**.

**4.** **Não.** Ele usa **multicast** no lugar do broadcast.

**5.** /26 → máscara .192, **bloco 64**. Sub-redes: .0, **.64**, .128, .192. A **2ª** é a `.64`:
- Rede `10.0.0.64`, hosts `10.0.0.65`–`10.0.0.126`, broadcast `10.0.0.127`.

**6.** 2⁸−2 = 254 (pouco); 2⁹−2 = **510** ≥ 500 → h = 9 → /n = 32−9 = **/23** (máscara 255.255.254.0).

**7. (VLSM — ordem maior→menor):**
| Setor | Hosts | Prefixo | Rede | Faixa de hosts | Broadcast |
|---|---|---|---|---|---|
| A | 120 | /25 | 192.168.0.0 | .1 – .126 | .127 |
| B | 50 | /26 | 192.168.0.128 | .129 – .190 | .191 |
| C | 25 | /27 | 192.168.0.192 | .193 – .222 | .223 |
| D | 2 | /30 | 192.168.0.224 | .225 – .226 | .227 |

(Sobra `.228`–`.255` livre.)

**8.** **PAT (NAT overload)** — vários privados em 1 público. Diferencia as conexões pelo **número da porta**.

**9.** **Packet Tracer** = *simulação* (educacional, leve, não roda o SO real); **GNS3** = *emulação* (roda imagens reais do IOS, profissional, mais pesado).

**10.** **DDoS** = sobrecarrega um serviço com tráfego de muitas origens para tirá-lo do ar (indisponibilidade); **Phishing** = engana a pessoa (engenharia social) para roubar dados; **Spoofing** = falsifica a identidade de origem (IP/e-mail/ARP).

**11.** Adiciona uma regra na chain **INPUT** que **permite (ACCEPT)** pacotes **TCP** destinados à **porta 22** (SSH) da própria máquina.

**12.** **DROP** descarta o pacote **sem responder** (silêncio); **REJECT** descarta **e avisa** a origem com mensagem de erro.

**13.** **IDS detecta e alerta** (passivo); **IPS detecta e bloqueia** (ativo). O **IPS** fica **in-line** (no caminho do tráfego).

**14.** É quando o sistema **não detecta** um ataque que **realmente aconteceu** (deixou passar). É perigoso porque a ameaça age **sem ser percebida** — pior que o alarme falso.

---

## 🏁 Checklist final antes da prova

- [ ] Sei escrever a régua de pesos `128 64 32 16 8 4 2 1` de cabeça.
- [ ] Converto binário ↔ decimal nos dois sentidos.
- [ ] Decoro as classes A/B/C/D/E pelo 1º octeto e as faixas privadas.
- [ ] Sei IPv6: 128 bits, hex, as 2 regras de abreviação, sem broadcast.
- [ ] Calculo rede, broadcast, 1º/último host e nº de hosts pelo método do **bloco**.
- [ ] Entendo CIDR e escolho o prefixo por `2ʰ−2 ≥ hosts`.
- [ ] Faço VLSM do **maior para o menor**.
- [ ] Distingo NAT estático / dinâmico / **PAT (portas)**.
- [ ] Diferencio simulação (Packet Tracer) de emulação (GNS3) e virtualização.
- [ ] Conheço DDoS / phishing / spoofing e hardening básico.
- [ ] Leio/escrevo regras iptables e sei as chains INPUT/OUTPUT/FORWARD.
- [ ] **IDS detecta, IPS bloqueia** — e sei qual é in-line.

> 💪 **Bons estudos, e mandar bem na prova!** Releia este material resolvendo os exercícios com papel e caneta — é assim que o conteúdo "gruda".
