# chatbot-sistemas-digitales1
# =========================================
# 🤖 CHATBOT DE SISTEMAS DIGITALES EN COLAB
# =========================================

# 1. Instalación de librerías
!pip install transformers torch

# 2. Importar librerías
from transformers import pipeline

# 3. Cargar modelo (mejor que GPT-2)
chatbot = pipeline("text-generation", model="microsoft/DialoGPT-medium")

# 4. Configuración de personalidad
modo = "explicativo"  # puedes cambiar a "resumen"

personalidad = f"""
Eres un profesor experto en sistemas digitales.
Tu objetivo es explicar de forma clara, sencilla y paso a paso.

Temas que manejas:
- Sistema binario
- Compuertas lógicas (AND, OR, NOT, NAND, NOR, XOR)
- Álgebra de Boole
- Flip-flops
- Circuitos digitales
- Multiplexores y demultiplexores

Modo de respuesta: {modo}

Reglas:
- Explica como si el estudiante fuera principiante
- Usa ejemplos sencillos
- Sé claro y directo
- No des respuestas demasiado largas
"""

# 5. Función del chatbot
def preguntar(pregunta):
    prompt = personalidad + "\nUsuario: " + pregunta + "\nChatbot:"
    
    respuesta = chatbot(
        prompt,
        max_length=200,
        num_return_sequences=1,
        do_sample=True,
        temperature=0.7
    )
    
    texto = respuesta[0]['generated_text']
    
    # Limpiar respuesta (quitar prompt)
    respuesta_final = texto.split("Chatbot:")[-1].strip()
    
    return respuesta_final

# 6. Ejemplos automáticos (para probar)
print("===== PRUEBAS =====")
print("Pregunta: ¿Qué es una compuerta AND?")
print("Respuesta:", preguntar("¿Qué es una compuerta AND?"))

print("\nPregunta: ¿Qué es el sistema binario?")
print("Respuesta:", preguntar("¿Qué es el sistema binario?"))

# 7. Modo interactivo tipo chat
print("\n===== CHAT INTERACTIVO =====")
print("Escribe 'salir' para terminar\n")

while True:
    pregunta = input("Tú: ")
    
    if pregunta.lower() == "salir":
        print("Bot: ¡Hasta luego! 👋")
        break
    
    respuesta = preguntar(pregunta)
    print("Bot:", respuesta)
