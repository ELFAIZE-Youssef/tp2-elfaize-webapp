##Application JSF avec LangChain4j & Gemini
**Objectif**

Créer une application Web JSF permettant de discuter avec un LLM (Google Gemini) via LangChain4j, tout en conservant l’historique de la conversation grâce à la mémoire intégrée.

**Structure**

LlmClient.java → classe métier qui gère la connexion avec Gemini (clé GEMINI_KEY, modèle gemini-2.5-flash, mémoire de 10 messages).

Assistant.java → interface IA (String chat(String prompt)) utilisée par LangChain4j.

Bb.java → backing bean JSF  qui gère le rôle, la question, la réponse et l’affichage de la conversation.

CharsetFilter.java → filtre pour l’encodage UTF-8.

index.xhtml → page JSF avec formulaire, rôle système et zone de chat.

**Fonctions principales**

setSystemRole() → définit le rôle système (assistant, traducteur, guide) et vide la mémoire.

ask() → envoie la question au LLM et renvoie la réponse.

Mémoire de chat automatique via MessageWindowChatMemory.