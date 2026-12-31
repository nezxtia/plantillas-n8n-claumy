# Cómo aportar

[English below](#contributing-in-english)

¿Tienes una automatización de n8n que le ahorra trabajo a un pequeño negocio? Compártela. También ayudan los avisos de fallos, las traducciones y las explicaciones más claras.

## Aportar una plantilla

1. Si es una idea nueva, abre antes un [issue de propuesta](https://github.com/nezxtia/plantillas-n8n-claumy/issues/new/choose), así no trabajas en balde.
2. Exporta el flujo desde n8n (menú `...` > **Download**) y guárdalo en `plantillas/` con el número siguiente: `06-nombre-corto.json`.
3. Pasa el revisor (necesitas Node 18.3 o posterior) y corrige los errores:

   ```bash
   npx github:nezxtia/n8n-workflow-check plantillas/
   ```

4. Añade la plantilla a la tabla del README, con una sección corta: qué hace, qué servicios necesita y qué has probado.
5. Abre un pull request. El mismo revisor se ejecuta solo en cada uno.

## Qué debe cumplir una plantilla

- **Sin datos reales.** Ni claves, ni credenciales, ni datos fijados (*pinned data*), ni nombres, correos o teléfonos de nadie. Usa `hola@ejemplo.com` y `600 000 000`. El revisor ayuda, pero no reconoce nombres ni direcciones: mira el archivo tú también.
- **Un nodo Configuración** al principio con todo lo que cambia de un negocio a otro.
- **Notas adhesivas** que expliquen cómo funciona, cómo se configura y qué se puede personalizar.
- **Los fallos se ven.** Los nodos que hablan con un servicio externo tienen salida de error, avisan al dueño y dejan la ejecución en rojo.
- **Sin mensajes duplicados.** No actives reintentos en un nodo que envía algo a un cliente.
- **Probada** en n8n 2.x. Di en el pull request qué has probado y qué no.

Un aviso (*warning*) del revisor no bloquea el pull request. Si lo dejas, explica por qué.

## Arreglar una plantilla

Importa el archivo, haz el cambio en n8n, expórtalo de nuevo y comprueba con `git diff` que solo cambia lo que querías. Un pull request por plantilla se revisa mucho antes.

Al aportar aceptas que tu trabajo se publique con la licencia [MIT](LICENSE) del proyecto.

## Contributing in English

New templates, fixes and translations are welcome, and you can write issues and pull requests in English.

1. For a new template, open a [proposal issue](https://github.com/nezxtia/plantillas-n8n-claumy/issues/new/choose) first.
2. Save the exported workflow in `plantillas/` with the next number, then run `npx github:nezxtia/n8n-workflow-check plantillas/` and fix the errors.
3. Follow the existing structure: one **Configuración** node with every setting, sticky notes that explain the setup, an error branch that alerts the owner, and no retries on nodes that message customers.
4. Never include real keys, credentials, pinned data or personal data. Use `user@example.com`.
5. Add the template to the README and say in the pull request what you tested and on which n8n version.

Contributions are released under the project's [MIT](LICENSE) license.
