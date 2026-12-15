import express from "express";
import cors from "cors";
import dotenv from "dotenv";
import OpenAI from "openai";
import rateLimit from "express-rate-limit";

dotenv.config();

const app = express();
const PORT = process.env.PORT || 3000;

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY
});

const allowedOrigins = (
  process.env.FRONTEND_ORIGIN || "https://luziyop10.github.io"
).split(",").map(origin => origin.trim());

app.use(cors({
  origin(origin, callback) {
    if (!origin || allowedOrigins.includes(origin)) {
      return callback(null, true);
    }
    callback(new Error("Origin tidak diizinkan"));
  }
}));

app.use(express.json({ limit: "20kb" }));

app.get("/api/health", (req, res) => {
  res.json({
    status: "online",
    message: "LUZI AI Backend aktif!"
  });
});

app.use("/api/chat", rateLimit({
  windowMs: 60 * 1000,
  limit: 20
}));

app.post("/api/chat", async (req, res) => {
  try {
    const { message } = req.body;

    if (typeof message !== "string" || !message.trim()) {
      return res.status(400).json({
        error: "Pesan tidak boleh kosong."
      });
    }

    if (message.length > 4000) {
      return res.status(400).json({
        error: "Pesan terlalu panjang."
      });
    }

    const response = await openai.chat.completions.create({
      model: process.env.OPENAI_MODEL || "gpt-4o-mini",
      messages: [
        {
          role: "system",
          content: "Kamu adalah LUZI AI, asisten AI yang ramah, cerdas, jelas, dan membantu pengguna dalam bahasa yang mereka gunakan."
        },
        {
          role: "user",
          content: message.trim()
        }
      ]
    });

    res.json({
      reply: response.choices[0].message.content
    });

  } catch (error) {
    console.error("Kesalahan LUZI AI:", error.message);

    res.status(500).json({
      error: "Maaf, LUZI AI sedang mengalami gangguan. Coba lagi nanti."
    });
  }
});

app.listen(PORT, () => {
  console.log(`LUZI AI berjalan di port ${PORT}`);
});
