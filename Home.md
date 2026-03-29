import tkinter as tk
from tkinter import messagebox

def añadir_tarea(event=None):
    """Manejador para añadir una tarea desde la entrada de texto."""
    tarea = entrada_tarea.get()
    if tarea != "":
        # Insertamos la tarea en la lista
        lista_tareas.insert(tk.END, tarea)
        # Limpiamos el campo de entrada
        entrada_tarea.delete(0, tk.END)
    else:
        messagebox.showwarning("Advertencia", "¡Debes escribir una tarea!")

def eliminar_tarea():
    """Manejador para eliminar la tarea seleccionada."""
    try:
        seleccion = lista_tareas.curselection()
        lista_tareas.delete(seleccion)
    except:
        messagebox.showwarning("Advertencia", "Selecciona una tarea para eliminar.")

def marcar_completada():
    """Modifica el aspecto visual de la tarea seleccionada."""
    try:
        index = lista_tareas.curselection()[0]
        tarea_texto = lista_tareas.get(index)
        
        # Si no está marcada ya, le añadimos un indicador visual
        if "✔" not in tarea_texto:
            lista_tareas.delete(index)
            lista_tareas.insert(index, f"{tarea_texto} ✔")
            lista_tareas.itemconfig(index, fg="green")
    except:
        messagebox.showwarning("Advertencia", "Selecciona una tarea para marcar.")

# 1. Configuración de la Ventana Principal
ventana = tk.Tk()
ventana.title("Mi Lista de Tareas")
ventana.geometry("400x450")

# 2. Interfaz Gráfica (Widgets)
# Campo de entrada (Entry)
entrada_tarea = tk.Entry(ventana, font=("Arial", 12))
entrada_tarea.pack(pady=10, padx=10, fill=tk.X)

# Vinculación de Evento: Tecla Enter
entrada_tarea.bind('<Return>', añadir_tarea)

# Botones de Acción
frame_botones = tk.Frame(ventana)
frame_botones.pack(pady=5)

btn_añadir = tk.Button(frame_botones, text="Añadir Tarea", command=añadir_tarea, bg="#e1f5fe")
btn_añadir.grid(row=0, column=0, padx=5)

btn_completar = tk.Button(frame_botones, text="Marcar Completada", command=marcar_completada, bg="#c8e6c9")
btn_completar.grid(row=0, column=1, padx=5)

btn_eliminar = tk.Button(frame_botones, text="Eliminar Tarea", command=eliminar_tarea, bg="#ffcdd2")
btn_eliminar.grid(row=0, column=2, padx=5)

# Lista de Tareas (Listbox)
lista_tareas = tk.Listbox(ventana, font=("Arial", 12), width=40, height=15)
lista_tareas.pack(pady=10, padx=10)

# Evento Opcional: Doble clic para completar
lista_tareas.bind('<Double-Button-1>', lambda e: marcar_completada())

# 3. Ejecución de la aplicación
ventana.mainloop()