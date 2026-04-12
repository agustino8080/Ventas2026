// index.js
import fs from "fs";
import fetch from "node-fetch";
import OpenAI from "openai";

const client = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

// Cargar catálogo JSON desde tu repo clonado localmente
const catalog = JSON.parse(fs.readFileSync("catalog.json", "utf8"));

async function processCatalog() {
  for (const item of catalog) {
    try {
      // Construir URL raw de GitHub para la imagen base
      const imageUrl = `https://raw.githubusercontent.com/agustino8080/Ventas2026/main/${item.image}`;

      // Descargar imagen base
      const res = await fetch(imageUrl);
      const buffer = await res.arrayBuffer();
      const imageFile = Buffer.from(buffer);

      // Llamada a la API de OpenAI para editar imagen
      const response = await client.images.edit({
        model: "gpt-image-1",
        prompt: item.prompt,
        image: imageFile,
        size: "1024x1024"
      });

      // Guardar resultado en carpeta output
      fs.writeFileSync(
        `output/${item.id}.png`,
        Buffer.from(response.data[0].b64_json, "base64")
      );

      console.log(`✅ Imagen generada: output/${item.id}.png`);
    } catch (err) {
      console.error(`❌ Error con ${item.id}:`, err.message);
    }
  }
}

processCatalog();
