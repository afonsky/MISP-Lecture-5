---
theme: seriph
addons:
  - "@twitwi/slidev-addon-ultracharger"
addonsConfig:
  ultracharger:
    inlineSvg:
      markersWorkaround: false
    disable:
      - metaFooter
      - tocFooter
background: /logo/mountain.jpg
highlighter: shiki
routerMode: hash
lineNumbers: false

css: unocss
title: AI in Particle Physics (Practical Course)
subtitle: Convolutional Neural Networks
date: 01/03/2026
venue: HSE
author: Alexey Boldyrev
---

<br>
<br>

# <span style="font-size:28.0pt" v-html="$slidev.configs.title?.replaceAll(' ', '<br/>')"></span>
# <span style="font-size:32.0pt" v-html="$slidev.configs.subtitle?.replaceAll(' ', '<br/>')"></span>
# <span style="font-size:18.0pt" v-html="$slidev.configs.author?.replaceAll(' ', '<br/>')"></span>

<span style="font-size:18.0pt" v-html="$slidev.configs.date?.replaceAll(' ', '<br/>')"></span>


<style>
  :deep(footer) { padding-bottom: 3em !important; }
</style>


---
src: ./slides/0_introduction.md
---

---
src: ./slides/1_convolutional_layer.md
---

---
src: ./slides/2_pooling_layer.md
---

---
src: ./slides/4_CNNs.md
---

---
src: ./slides/6_hep_applications.md
---

---
src: ./slides/0_end.md
---