---
# try also 'default' to start simple
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: Fondo.webp
# some information about your slides (markdown enabled)
title: Welcome to Slidev
info: |
  ## Slidev Starter Template
  Presentation slides for developers.

  Learn more at [Sli.dev](https://sli.dev)
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
# duration of the presentation
duration: 35min
---

# BLACK HAT
SOMBRERO NEGRO

<div @click="$slidev.nav.next" class="mt-12 py-1" hover:bg="white op-10">
  Press Space for next page <carbon:arrow-right />
</div>

<div class="abs-br m-6 text-xl">
  <button @click="$slidev.nav.openInEditor()" title="Open in Editor" class="slidev-icon-btn">
    <carbon:edit />
  </button>
  <a href="https://github.com/slidevjs/slidev" target="_blank" class="slidev-icon-btn">
    <carbon:logo-github />
  </a>
</div>

<!--
The last comment block of each slide will be treated as slide notes. It will be visible and editable in Presenter Mode along with the slide. [Read more in the docs](https://sli.dev/guide/syntax.html#notes)
-->

---
transition: fade-out
layout: image-right
image: hacker.webp
---

# HACKERS

Son ciberdelincuentes que violan la seguridad
de sistemas informaticos con fines maliciosos
o de beneficio propio.
Su motivacion principal es el dinero , que
pueden obtener robando datos. Extorsionando
o utilizando malware.
 Pueden actuar con fines maliciosos (como robar datos o realizar estafas) o con fines éticos (buscando fallos para mejorarlos). Se les suele categorizar en "hackers de sombrero blanco" (éticos) y "hackers de sombrero negro" (maliciosos), y un tercer grupo, los "sombrero gris", actúan de forma ambigua. 


<br>
<br>

Read more about [Why Slidev?](https://sli.dev/guide/why)

<!--
You can have `style` tag in markdown to override the style for the current page.
Learn more: https://sli.dev/features/slide-scope-style
-->

<style>
h1 {
  background-color: #2b6eb6ff;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>

<!--
Here is another comment.
-->

---
transition: slide-up
level: 2
layout: image-right
image: ejemplo.webp
---

# Ejemplos de hackeo de sombrero negro




## Data breach
Una violancion de datos se produce
cuando un hacker de sombrero negro
consigue penetrar en una cuenta o un
sistema y robo de datos sensibles.
Estas infracciones pueden provocar pérdidas financieras, daños a la reputación e interrupciones operativas para la organización victimizada.
Los ejemplos incluyen la violación masiva de Yahoo en 2014 y la violación de Equifax en 2017, las cuales involucraron a piratas informáticos de sombrero negro que robaron miles de millones de registros. 



<!-- https://sli.dev/guide/animations.html#click-animation -->
<img
  v-click
  class="absolute -bottom-9 -left-7 w-80 opacity-50"
  src="https://sli.dev/assets/arrow-bottom-left.svg"
  alt=""
/>
<p v-after class="absolute bottom-23 left-45 opacity-30 transform -rotate-10">Here!</p>

---
layout: image-right
image: malware.webp
---

# Malware

<br>
Es un tipo de software dañino que los
hackers de sombrero negro instalan en
un dispositivo o sistema.
 Es un término que engloba diversos tipos de programas dañinos como virus, ransomware y spyware, y se utiliza para robar información, interrumpir operaciones, obtener ganancias financieras o extorsionar a las víctimas. Para protegerse, es esencial usar un antivirus, mantener el software actualizado, realizar copias de seguridad y ser consciente de los riesgos, especialmente al descargar archivos o hacer clic en enlaces sospechosos. 



---
layout: image-right
image: ataque.jpg
---

# Ataques DDoSww
Es un tipo de taque cibernetico que
interrumpe el trafico en internet.el
servidor se ralentiza o cae por completo.

<br>

Los ataques se originan a partir de múltiples sistemas comprometidos, a menudo una botnet, lo que los hace difíciles de combatir. Sus objetivos pueden variar, desde causar interrupciones, extorsión, hacktivismo, hasta competencia empresarial. 





---
level: 2

---

# Otros tipos de hackers que debe conocer

#GRAY HAT-SOMBRERO GRIS
<br>
Operan en una zona gris etica,sin tener
fines maliciosos claros.
<br>
Ellos pueden utilizar métodos ilegales
para encontrar vulnerabilidades ,pero
luego pueden venderla informcion.
Sus acciones no tienen una intención maliciosa clara, pero pueden violar leyes o estándares éticos al operar sin permiso. Por ejemplo, pueden encontrar vulnerabilidades en un sistema sin autorización, y luego informar a la empresa o, a veces, publicar el hallazgo públicamente. 




---
layout: image-right
image: hat.avif
---

# WHITE HAT
#SOMBRERO BLANCO

<div grid="~ cols-2 gap-4">
<div>
Son hackers eticos que utilizan
sus habilidades para mejorar la
seguridad.
<br>
 los "white hats" operan legalmente, con el permiso de las empresas, y reportan los fallos para que sean corregidos. Este término proviene de la cultura de los westerns, donde los héroes solían vestir sombreros blancos. 


</div>
<div>



</div>
</div>

<!--
Presenter note with **bold**, *italic*, and ~~striked~~ text.

Also, HTML elements are valid:
<div class="flex w-full">
  <span style="flex-grow: 1;">Left content</span>
  <span>Right content</span>
</div>
-->

---
class: px-20
---

# CONCLUSION
Los Black Hat son hackers criminales que actúan sin permiso, con intención maliciosa y por lucro o daño.
<br>
Explotan vulnerabilidades para robar datos, extorsionar (ransomware), sabotear o vender información en la dark web.
<br>
Son ilegales, perseguidos por la ley y causan pérdidas millonarias a empresas, gobiernos y personas. por lo cual es peligroso.












<v-drag-arrow pos="67,452,253,46" two-way op70 />

---
src: ./pages/imported-slides.md
hide: false
---

---

# Monaco Editor

Slidev provides built-in Monaco Editor support.

Add `{monaco}` to the code block to turn it into an editor:

```ts {monaco}
import { ref } from 'vue'
import { emptyArray } from './external'

const arr = ref(emptyArray(10))
```

Use `{monaco-run}` to create an editor that can execute the code directly in the slide:

```ts {monaco-run}
import { version } from 'vue'
import { emptyArray, sayHello } from './external'

sayHello()
console.log(`vue ${version}`)
console.log(emptyArray<number>(10).reduce(fib => [...fib, fib.at(-1)! + fib.at(-2)!], [1, 1]))
```

---
layout: center
class: text-center
---

# Learn More

[Documentation](https://sli.dev) · [GitHub](https://github.com/slidevjs/slidev) · [Showcases](https://sli.dev/resources/showcases)

<PoweredBySlidev mt-10 />
