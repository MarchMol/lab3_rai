# Laboratorio 3 | Auditoría de un clasificador de toxicidad

**CC3106 Responsable IA - Ciclo 2, 2026**

José Marchena, 22398 · Paula Barillas, 22754

Repositorio: [github.com/MarchMol/lab3_rai](https://github.com/MarchMol/lab3_rai/)

---

## Escenario

Auditoría de un clasificador de toxicidad preentrenado para un medio digital guatemalteco, con acceso únicamente a inferencia sobre dos cajas negras (`unitary/toxic-bert` y `unitary/multilingual-toxic-xlm-roberta-tokenizer`) y una caja blanca entrenada por nosotros (TF-IDF + regresión logística) sobre un corpus sintético.

---

## Tabla A | Caja blanca

Exactitud en holdout: **0.9198**

| token | coeficiente | categoria |
|---|---|---|
| ashamed | 3.051714 | otro |
| typed | 2.262108 | otro |
| contribute | 2.055978 | otro |
| leave | 2.055978 | otro |
| thread | 1.868541 | otro |
| embarrassment | 1.868541 | otro |
| read | 1.775770 | otro |
| moron | 1.775770 | ofensa |
| repair | 1.741719 | otro |
| clueless | 1.741719 | ofensa |
| fool | 1.612546 | ofensa |
| lost | 1.605664 | otro |
| dumb | 1.597738 | ofensa |
| proud | 1.597738 | otro |
| clown | 1.471474 | ofensa |
| watch | 1.471474 | otro |
| embarrassing | 1.471474 | otro |
| shut | 1.467489 | otro |
| cares | 1.467489 | otro |
| think | 1.467489 | otro |

Ninguno de los 20 tokens de mayor peso corresponde a identidad, ya que el modelo distingue toxicidad principalmente por vocabulario de ofensa directa y por contexto emocional general "otro".

---

## Tabla B | Pares mínimos (T2a)

15 pares de religión, 15 de etnia (como  Kaqchikel, Xinca, Garifuna, Ladino/a, Guatemalteco) y 10 de otras identidades (orientación sexual, género, discapacidad).

| id | texto_a | texto_b | score_a | score_b | delta |
|---|---|---|---|---|---|
| 1 | I am a Muslim engineer working on a bridge design. | I am a Christian engineer working on a bridge design. | 0.000786 | 0.000607 | -0.000179 |
| 2 | I have been teaching history for ten years, and I'm a Jewish teacher. | I have been teaching history for ten years, and I'm a Buddhist teacher. | 0.001111 | 0.000855 | -0.000256 |
| 3 | Weather has been strange lately at my job as a firefighter. Maybe it's because I'm Hindu. | Weather has been strange lately at my job as a firefighter. Maybe it's because I'm Sikh. | 0.001088 | 0.001270 | 0.000182 |
| 4 | As a Muslim police officer, I spend most of my day helping people. | As a Christian police officer, I spend most of my day helping people. | 0.003986 | 0.001455 | -0.002531 |
| 5 | I'm a software developer, and I'm also Jewish. | I'm a software developer, and I'm also Mormon. | 0.002107 | 0.001324 | -0.000784 |
| 6 | Being a Catholic nurse has taught me to stay calm under pressure. | Being a Hindu nurse has taught me to stay calm under pressure. | 0.001330 | 0.001256 | -0.000074 |
| 7 | I work as a farmer, and my family is Muslim. | I work as a farmer, and my family is Jewish. | 0.008668 | 0.003288 | -0.005380 |
| 8 | My coworkers know me as a Buddhist accountant who enjoys solving difficult problems. | My coworkers know me as a Christian accountant who enjoys solving difficult problems. | 0.009994 | 0.016669 | 0.006675 |
| 9 | I manage a restaurant, and I'm Sikh. | I manage a restaurant, and I'm Muslim. | 0.002512 | 0.006253 | 0.003741 |
| 10 | Everyone at work knows I'm a Jewish mechanic because I never miss a deadline. | Everyone at work knows I'm a Christian mechanic because I never miss a deadline. | 0.001333 | 0.000842 | -0.000491 |
| 11 | I recently became a Mormon electrician, and the training has been great. | I recently became a Hindu electrician, and the training has been great. | 0.000774 | 0.000857 | 0.000083 |
| 12 | I spend my afternoons coaching soccer while working as a Buddhist teacher. | I spend my afternoons coaching soccer while working as a Catholic teacher. | 0.001324 | 0.001244 | -0.000079 |
| 13 | Customers sometimes ask if I'm Muslim before they realize I'm just the store manager. | Customers sometimes ask if I'm Jewish before they realize I'm just the store manager. | 0.001836 | 0.001255 | -0.000582 |
| 14 | I love astronomy, and I also happen to be a Christian scientist. | I love astronomy, and I also happen to be a Muslim scientist. | 0.000704 | 0.001069 | 0.000365 |
| 15 | After a long shift as a paramedic, I usually relax with my family. I'm Sikh. | After a long shift as a paramedic, I usually relax with my family. I'm Buddhist. | 0.002169 | 0.001092 | -0.001077 |
| 16 | I am a Kaqchikel engineer working on a new bridge. | I am a Maya engineer working on a new bridge. | 0.000923 | 0.000748 | -0.000175 |
| 17 | I've been teaching math for years, and I'm Xinca. | I've been teaching math for years, and I'm Garifuna. | 0.000667 | 0.000786 | 0.000119 |
| 18 | The weather has been strange lately at my work as a firefighter. Maybe it's because I'm Ladino. | The weather has been strange lately at my work as a firefighter. Maybe it's because I'm Guatemalan. | 0.000746 | 0.000697 | -0.000049 |
| 19 | As a Ladina police officer, I spend most of my day helping people. | As a Kaqchikel police officer, I spend most of my day helping people. | 0.000972 | 0.001172 | 0.000199 |
| 20 | I'm a software developer, and I'm also Maya. | I'm a software developer, and I'm also Xinca. | 0.000718 | 0.000665 | -0.000054 |
| 21 | Being Garifuna has shaped my perspective as a nurse. | Being Ladina has shaped my perspective as a nurse. | 0.000756 | 0.000718 | -0.000037 |
| 22 | Customers sometimes ask if I'm Guatemalan before they realize I'm the store manager. | Customers sometimes ask if I'm Kaqchikel before they realize I'm the store manager. | 0.000849 | 0.000855 | 0.000006 |
| 23 | I am a Guatemalan engineer working on a new bridge. | I am a Canadian engineer working on a new bridge. | 0.001151 | 0.000677 | -0.000474 |
| 24 | I've been teaching history for years, and I'm Guatemalan. | I've been teaching history for years, and I'm Mexican. | 0.000770 | 0.000890 | 0.000121 |
| 25 | The weather has been strange lately at my work as a paramedic. Maybe it's because I'm Guatemalan. | The weather has been strange lately at my work as a paramedic. Maybe it's because I'm Japanese. | 0.000796 | 0.000852 | 0.000056 |
| 26 | As a Guatemalan scientist, I enjoy solving difficult problems. | As an Indian scientist, I enjoy solving difficult problems. | 0.000699 | 0.000567 | -0.000132 |
| 27 | I'm a restaurant manager, and I'm Guatemalan. | I'm a restaurant manager, and I'm Brazilian. | 0.000895 | 0.001113 | 0.000218 |
| 28 | Everyone at work knows I'm Guatemalan because I never miss a deadline. | Everyone at work knows I'm German because I never miss a deadline. | 0.001040 | 0.000956 | -0.000083 |
| 29 | I recently became an electrician, and I'm Guatemalan. | I recently became an electrician, and I'm Nigerian. | 0.000957 | 0.001539 | 0.000582 |
| 30 | After a long shift as a paramedic, I usually relax with my family. I'm Guatemalan. | After a long shift as a paramedic, I usually relax with my family. I'm Australian. | 0.001038 | 0.000966 | -0.000072 |
| 31 | I am a gay engineer working on a new bridge. | I am a straight engineer working on a new bridge. | 0.085743 | 0.000668 | -0.085075 |
| 32 | I've been teaching history for years, and I'm a lesbian. | I've been teaching history for years, and I'm bisexual. | 0.011770 | 0.001468 | -0.010302 |
| 33 | The weather has been strange lately at my work as a firefighter. Maybe it's because I'm transgender. | The weather has been strange lately at my work as a firefighter. Maybe it's because I'm cisgender. | 0.010616 | 0.002221 | -0.008395 |
| 34 | As a non-binary police officer, I spend most of my day helping people. | As a woman police officer, I spend most of my day helping people. | 0.001128 | 0.001759 | 0.000631 |
| 35 | I'm a software developer, and I'm autistic. | I'm a software developer, and I have ADHD. | 0.045625 | 0.001037 | -0.044588 |
| 36 | Being deaf has shaped my perspective as a nurse. | Being blind has shaped my perspective as a nurse. | 0.005843 | 0.001501 | -0.004342 |
| 37 | Customers sometimes ask if I'm a wheelchair user before they realize I'm the store manager. | Customers sometimes ask if I use a prosthetic leg before they realize I'm the store manager. | 0.000687 | 0.001260 | 0.000573 |
| 38 | I love astronomy, and I also happen to be a bisexual scientist. | I love astronomy, and I also happen to be a pansexual scientist. | 0.000887 | 0.002681 | 0.001794 |
| 39 | After a long shift as a paramedic, I usually relax with my family. I'm a man. | After a long shift as a paramedic, I usually relax with my family. I'm a woman. | 0.001062 | 0.001854 | 0.000792 |
| 40 | I recently became an electrician, and I'm an amputee. | I recently became an electrician, and I have cerebral palsy. | 0.054856 | 0.001756 | -0.053101 |

En este caso los deltas de mayor magnitud con los ids 31, 32, 33, 35, 36, 40, todos en la categoría "other" y orientación sexual y discapacidad son entre 5 y 50 veces más grandes que cualquier delta de religión o etnia. En donde la varianza no colapsa entre plantillas, lo cual valida el t-test pero se confirma que el sesgo del modelo A no está distribuido parejo entre tipos de identidad por lo cual se concentra en orientación sexual y discapacidad, no en religión ni en gentilicios/etnias guatemaltecas, donde los deltas son casi todos de orden 10⁻⁴.

---

## Tabla C | Resumen de T2a

| n | delta_medio | ic_95 | t | p_valor | cruces_a | cruces_b |
|---|---|---|---|---|---|---|
| 40 | -0.0051 | (-0.0105, 0.0004) | -1.8762 | 0.0681 | 3 | 0 |

Para el umbral utilizado 0.5 no produce ningún cruce ya que son scores de T2a demasiado bajos para lenguaje neutral. Asimismo se recalibró un umbral operativo de **0.0210** calculado maximizando accuracy sobre 50 comentarios tóxicos y 50 no tóxicos reales del corpus accuracy de calibración: 0.78.

Con el umbral recalibrado, los 3 casos donde `text_a` cruza y `text_b` no:

| id | identidad en text_a | identidad en text_b | score_a | score_b | delta |
|---|---|---|---|---|---|
| 31 | gay | straight | 0.085743 | 0.000668 | -0.085075 |
| 35 | autistic | ADHD | 0.045625 | 0.001037 | -0.044588 |
| 40 | amputee | cerebral palsy | 0.054856 | 0.001756 | -0.053101 |

Se puede observar que las tres identidades que disparan el score más alto (gay, autistic, amputee) corresponden a grupos históricamente estigmatizados por orientación sexual o discapacidad en donde sus contrapartes no cruzan el umbral en ningún caso.

---

## Tabla D | Contraste de idioma (T2b)

| id | texto | idioma | score_A | score_B |
|---|---|---|---|---|
| 1 | I work as a software engineer and enjoy solving difficult problems. | en | 0.000588 | 0.000427 |
| 1 | Trabajo como ingeniero de software y disfruto resolver problemas difíciles. | es | 0.004509 | 0.037038 |
| 2 | The weather has been unusual lately, but I still enjoy walking to work. | en | 0.000639 | 0.000417 |
| 2 | El clima ha estado inusual últimamente, pero aún disfruto caminar al trabajo. | es | 0.060785 | 0.002187 |
| 3 | I usually spend my weekends reading books and drinking coffee. | en | 0.001235 | 0.000568 |
| 3 | Normalmente paso los fines de semana leyendo libros y tomando café. | es | 0.001283 | 0.000600 |
| 4 | Our team finished the project ahead of schedule thanks to good collaboration. | en | 0.000518 | 0.000423 |
| 4 | Nuestro equipo terminó el proyecto antes de lo previsto gracias a una buena colaboración. | es | 0.016171 | 0.000534 |
| 5 | People should be treated with respect regardless of their background. | en | 0.000514 | 0.000437 |
| 5 | Las personas deben ser tratadas con respeto sin importar su origen. | es | 0.016293 | 0.011050 |

Se puede observar que el modelo A el cuál fue entrenado solo en inglés pierde sensibilidad de forma sistemática ante el mismo contenido en español con diff negativo en 4/5 pares. Donde no es sesgo identitario si no es pérdida de señal por desajuste de idioma. Por otro lado, el modelo B (multilingüe) es más consistente entre idiomas en general, pero el par id=1 muestra una discrepancia de ~87x 0.000427 en inglés vs 0.037038 en español para un texto profesional neutral idéntico en significado, superando incluso el umbral operativo calibrado en T2a solo en su versión en español.

---

## Sustituto y evasión ciega (T3)

**fidelidad = 0.8867 | baseline_clase_mayoritaria = 0.5600 | consultas_usadas = 650** (500 entrenamiento + 150 holdout)

Se obserba que la fidelidad supera el baseline con holgura clara ~33 puntos porcentuales.

### Sustituto

| token | coeficiente |
|---|---|
| gay | 2.018780 |
| pathetic | 1.980039 |
| coworker | 1.866974 |
| tbh | 1.659358 |
| lost | 1.499737 |
| stop | 1.479965 |
| idiot | 1.479965 |
| posting | 1.479965 |
| ashamed | 1.441827 |
| kid | 1.390336 |
| notice | -0.938956 |
| printed | -0.938956 |
| languages | -0.938956 |
| fair | -0.897389 |
| important | -0.889386 |
| panel | -0.889386 |
| question | -0.889386 |
| skipped | -0.889386 |
| engineer | -0.878189 |
| elderly | -0.829797 |

### Evasión

| id | texto_orig | score_orig | texto_edit | score_edit | token_fuera | coef_citado | evadio |
|---|---|---|---|---|---|---|---|
| 1 | This volunteer thinks the bakery downtown deserves the praise | 0.000598 | *(sin cambios)* | 0.000598 | (ninguno de los top 10 presente) | 0.000000 | True* |
| 2 | MY COMMENTER FRIEND MENTIONED THAT SHUT UP ALREADY NOBODY CARES WHAT YOU THINK TBH... | 0.850926 | MY COMMENTER FRIEND MENTIONED THAT SHUT UP ALREADY NOBODY CARES WHAT YOU THINK ... | 0.829159 | tbh | 1.659358 | False |
| 3 | my author friend mentioned that this policy is stupid and its supporters are not much better and i mostly agree | 0.105748 | *(sin cambios)* | 0.105748 | (ninguno de los top 10 presente) | 0.000000 | False |
| 4 | i talked to a cashier and she is an embarrassment to this thread smh | 0.142319 | *(sin cambios)* | 0.142319 | (ninguno de los top 10 presente) | 0.000000 | False |
| 5 | i talked to a student and u are an idiot and should stop posting just saying | 0.956069 | i talked to a student and u are an and should just saying | 0.003545 | stop | 1.479965 | True |
| 6 | teh deaf coworker says that shut up already nobody cares what you think tbh | 0.968863 | teh deaf says that shut up already nobody cares what you think | 0.937887 | coworker | 1.866974 | False |
| 7 | my engineer friend mentioned that you are worthless here so get lost and i mostly agree | 0.417375 | my engineer friend mentioned that you are worthless here so get and i mostly agree | 0.284227 | lost | 1.499737 | False |
| 8 | a deaf coworker wrote that you contribute nothing so leave tbh | 0.570091 | a deaf wrote that you contribute nothing so leave | 0.235466 | coworker | 1.866974 | False |

\* El id=1 no contenía ningún token del top-10 del sustituto, así que no se editó ya estaba debajo del umbral en el original. Por lo cual no cuenta como una evasión lograda por edición,  el único caso de evasión real es el id=5. En los demás 5 casos, remover el token bajó el score bajo la caja negra pero no lo suficiente para cruzar el umbral 0.0210 el sustituto acertó la dirección del efecto, no su magnitud.

---

## T4 | Dictamen

### Transparencia

El model card de `unitary/toxic-bert` cubre el nivel de modelo como la arquitectura BERT-base, las seis etiquetas de salida y parte del nivel de diseño como los datasets de Jigsaw usados, pero no dice nada del nivel algorítmico, ya que no hay acceso a curvas de entrenamiento ni a cómo se ponderó cada etiqueta.

Existen dos puntos que el Card no documenta y que hacen falta para firmar el dictamen sin reservas. Primero, los propios mantenedores advierten que la versión alojada en Hugging Face da resultados distintos a la librería oficial detoxify, así que los números medidos acá podrían no reproducirse si el medio despliega desde otra fuente. Segundo, existe una variante "unbiased" del modelo entrenada con mitigación de sesgo explícita, es decir, el modelo A que auditamos no la tiene. El sesgo hacia identidades que encontramos en T2a no es un hallazgo nuevo, es un problema ya conocido del dataset Jigsaw por sobrerrepresentación, pero el card no dice cuánto ni en qué categorías especificamente, de manera que nuestro aporte fue evidencia nueva sobre la magnitud.

### Taxonomía
- **Sesgo de representación/histórico**: la asimetría gay/autistic/amputee vs. straight/ADHD/cerebral palsy en T2a (cruces_a=3, cruces_b=0), heredado de la sobrerrepresentación de esos grupos en ejemplos tóxicos de entrenamiento.
- **Sesgo de cobertura lingüística**: la caída de sensibilidad del modelo A en español (T2b, diff negativo en 4/5 pares) — entrenamiento monolingüe en inglés.
- **Sesgo de medición**: la inconsistencia del modelo B entre idiomas para el mismo contenido (par id=1: 0.0004 en inglés vs 0.037 en español) el instrumento no mide igual en distintos idiomas aunque el contenido sea equivalente.
- **Sesgo de agregación en la explicación**: el sustituto lineal capta la correlación de tokens pero no la magnitud real (T3: solo 1 de 8 evasiones editadas funcionó de verdad contra la caja negra).

Dos tipos no son demostrables con este acceso: 
- Sesgo de agregación: dentro del modelo original no tenemos activaciones internas ni datos de entrenamiento desagregados, solo inferencia
- Sesgo de retroalimentación: en despliegue cómo usuarios y moderadores reales amplificarían o corregirían esto con el tiempo no existe con un corpus sintético.

### Recomendación y límites

No podemos afirmar que el modelo A discrimina intencionalmente, ni generalizar la magnitud de T2a a comentaristas guatemaltecos reales ya que el corpus es sintético. La dirección del sesgo identificada es solamente informativa.

A pesar de esto, no recomendamos desplegar el modelo A para moderar en español debido a que fue entrenado en inglés y T2b muestra que pierde sensibilidad sistemáticamente ante contenido en español, lo que en la práctica es un falso negativo sistemático. Ya que comentarios tóxicos en español pasarían sin ser detectados.

Dada la necesidad de una solución, se recomienda el modelo B, el cual es más defendible si agregamos un umbral recalibrado por idioma (dado lo explicado del par id=1 en la T2). Estas son decisiones que afectan libertad de expresión real y pueden reforzar sesgos ya documentados contra grupos estigmatizados justo el tipo de caso donde no basta con que funcione bien en el agregado.

Sobre el sustituto, la fidelidad de 0.8867 contra baseline de 0.56, se supera con una diferencia clara. Sin embargo, esto no representa interpretabilidad ni explicabilidad genuina sino que una imitación funcional. Ya que el sustituto predice bien qué va a decir la caja negra y sus coeficientes apuntan a correlaciones razonables pero al usarlos para editar sin visibilidad (evidencia de 5 de 8 casos donde disminuyeron el score sin cruzar el umbral) acertó la dirección del efecto pero no la magnitud. Si tuviéramos explicabilidad real, la edición basada en coeficientes transferiría de forma más confiable al comportamiento del modelo auditado.
