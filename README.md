contactos = {
    "Juan": {"telefono": "0414-1234567", "email": "juan@mail.com"},
    "Maria": {"telefono": "0412-7654321", "email": "maria@mail.com"},
    "Pedro": {"telefono": "0416-9876543", "email": "pedro@mail.com"}
}

def mostrar_contactos():
    print("\nLista de contactos:")
    for nombre, datos in contactos.items():
        print(f"{nombre} -> Tel: {datos['telefono']}, Email: {datos['email']}")

def modificar_contacto(nombre, telefono=None, email=None):
    if nombre in contactos:
        if telefono:
            contactos[nombre]["telefono"] = telefono
        if email:
            contactos[nombre]["email"] = email
        print(f"\nContacto {nombre} modificado correctamente.")
    else:
        print(f"\nEl contacto {nombre} no existe.")

def eliminar_contacto(nombre):
    if nombre in contactos:
        del contactos[nombre]
        print(f"\nContacto {nombre} eliminado.")
    else:
        print(f"\nEl contacto {nombre} no existe.")

mostrar_contactos()

modificar_contacto("Juan", telefono="0414-9999999")
mostrar_contactos()

eliminar_contacto("Maria")
mostrar_contactos()
