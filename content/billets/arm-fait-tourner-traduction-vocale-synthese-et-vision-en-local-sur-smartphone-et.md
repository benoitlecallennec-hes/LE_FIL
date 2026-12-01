---
uid: 01m8rq4hrtcxy5rsm0tsawbmrf
title: Arm fait tourner traduction vocale, synthèse et vision en local sur smartphone et Raspberry Pi
date: 2026-11-30T11:16:32.000Z
source: Hugging Face Blog
link: https://huggingface.co/blog/Arm/edge-ai-in-wonderland
tags:
  - ia
lang: en
level: intermediate
format: article
reading_time: 7
summary: Gian Marco Iodice (Arm) présente un pipeline de traduction vocale en direct qui tourne entièrement sur l'appareil, sans réseau. Il s'appuie sur des modèles quantifiés et des moteurs comme LiteRT, `ExecuTorch` et `llama.cpp`, accélérés par KleidiAI et SME2.
takeaways:
  - "La traduction vocale tient en quatre étapes locales : détection de la parole (Silero VAD), transcription (Parakeet TDT), traduction (Hy-MT2) et synthèse vocale (Qwen3-TTS ou Phonon-31M)."
  - Quantifié sur 2 bits au format GGUF, Hy-MT2 1.8B couvre 33 langues en environ 600 Mo.
  - "Un seul cœur CPU Arm suffit pour la synthèse vocale : environ 240 ms avec SME2 sur un Galaxy S26, et environ 128 ms sur un Raspberry Pi 5."
  - Ces modèles tournent sur LiteRT, `ExecuTorch`, MNN ou `llama.cpp`, accélérés par KleidiAI.
missing:
  - image principale (og:image) non confirmée
status: rejected
draft: true
featured: false
---
L'article reprend une conférence donnée à Arm Create, à Shenzhen. Il défend l'IA en périphérie (edge AI), c'est-à-dire des modèles qui tournent directement sur le téléphone ou la carte, sans connexion réseau. La démonstration principale est une traduction vocale en direct en quatre étapes. Silero VAD détecte le début et la fin de la parole : le mode mains libres n'exige aucun bouton et les silences ne sont pas traités. Parakeet TDT 0.6B, en `INT8` sous LiteRT, transcrit la parole dans 25 langues européennes et reconnaît automatiquement la langue parlée. Hy-MT2 1.8B, de Tencent, traduit vers et depuis 33 langues. Enfin, Qwen3-TTS ou Phonon-31M produit la voix.

La quantification permet de tenir sur un téléphone. Hy-MT2 est quantifié sur 2 bits et distribué au format GGUF. Il occupe environ 600 Mo, et ses poids bruts prennent seize fois moins de place qu'en 32 bits. Selon l'auteur, le modèle garde l'essentiel de sa précision de traduction. Côté synthèse vocale, Qwen3-TTS 0.6B Custom Voice tourne sur un Samsung Galaxy S26 avec environ 240 ms de latence. Il n'utilise qu'un seul cœur CPU Arm, accéléré par SME2 (Scalable Matrix Extension 2). Phonon-31M, de Gradium, atteint environ 128 ms de latence sur un seul cœur d'un Raspberry Pi 5 et parle 2,5 fois plus vite que le temps réel. Une démonstration de clonage de voix avec Qwen3-TTS 0.6B Base tourne sur un vivo X300.

L'auteur mentionne aussi une liseuse qui réutilise ces mêmes modèles et d'autres usages. En vision, YOLO26n, Depth Anything v3 small et ZipDepth détectent les objets et estiment la profondeur pour un robot. Pour les réunions, Nemotron-3 Diarization identifie qui parle, et Gemma 4 E2B, exécuté via LiteRT-LM, résume la réunion et en extrait les actions à mener. NeuDecide, un modèle `INT4` très compact, choisit en temps réel l'outil qu'un agent doit appeler. FLUX.2 Klein 4B génère des images à partir de texte et Mobile SAM segmente les objets. Ces modèles s'exécutent avec LiteRT, `ExecuTorch`, MNN ou `llama.cpp`, accélérés sur CPU par Arm KleidiAI. Ils sont proposés sur l'Arm AI Portal et dans l'organisation Arm de Hugging Face.
