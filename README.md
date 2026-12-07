# tarea-4componentes-praticos
a continuación se presenta el desarrollo practico de la tarea 4 de programación 
from abc import ABC, abstractmethod
from datetime import datetime

# -------------------- EXCEPCIONES PERSONALIZADAS --------------------
class DatoInvalidoError(Exception):
    pass

class ReservaNoDisponibleError(Exception):
    pass

class ParametroFaltanteError(Exception):
    pass

# -------------------- CLASE ABSTRACTA ENTIDAD --------------------
class Entidad(ABC):
    def __init__(self, id_entidad):
        self._id_entidad = id_entidad

    @abstractmethod
    def mostrar_informacion(self):
        pass

# -------------------- CLASE CLIENTE --------------------
class Cliente(Entidad):
    def __init__(self, id_entidad, nombre, correo, telefono):
        super().__init__(id_entidad)
        self.__nombre = nombre
        self.__correo = correo
        self.__telefono = telefono

    def validar_datos(self):
        if len(self.__nombre.strip()) == 0:
            raise DatoInvalidoError("El nombre no puede estar vacío")
        if "@" not in self.__correo:
            raise DatoInvalidoError("El correo es inválido")
        if len(self.__telefono) < 7:
            raise DatoInvalidoError("El teléfono es muy corto")

    def mostrar_informacion(self):
        return f"Cliente ID: {self._id_entidad}, Nombre: {self.__nombre}, Correo: {self.__correo}"

# -------------------- CLASE ABSTRACTA SERVICIO --------------------
class Servicio(ABC):
    def __init__(self, id_servicio, nombre):
        self.id_servicio = id_servicio
        self.nombre = nombre

    @abstractmethod
    def calcular_costo(self, duracion):
        pass

    @abstractmethod
    def describir_servicio(self):
        pass

# -------------------- SERVICIOS ESPECIALIZADOS (HERENCIA + POLIMORFISMO) --------------------
class ReservaSala(Servicio):
    def calcular_costo(self, duracion):
        return duracion * 15000

    def describir_servicio(self):
        return "Reserva de sala para reuniones y eventos"

class AlquilerEquipo(Servicio):
    def calcular_costo(self, duracion):
        return duracion * 8000

    def describir_servicio(self):
        return "Alquiler de equipos tecnológicos"

class AsesoriaEspecializada(Servicio):
    def calcular_costo(self, duracion):
        return duracion * 30000

    def describir_servicio(self):
        return "Asesoría profesional especializada"

# -------------------- CLASE RESERVA --------------------
class Reserva:
    def __init__(self, cliente, servicio, duracion):
        self.cliente = cliente
        self.servicio = servicio
        self.duracion = duracion
        self.estado = "Pendiente"

    def confirmar_reserva(self):
        self.estado = "Confirmada"

    def cancelar_reserva(self):
        self.estado = "Cancelada"

    def procesar_reserva(self):
        costo = self.servicio.calcular_costo(self.duracion)
        return f"Reserva {self.estado}, Costo total: ${costo}"

# -------------------- FUNCIÓN PARA REGISTRAR LOGS --------------------
def registrar_log(mensaje):
    fecha = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    with open("logs_sistema.txt", "a", encoding="utf-8") as archivo:
        archivo.write(f"[{fecha}] {mensaje}\n")
    print(f"📝 LOG REGISTRADO: {mensaje}")

# -------------------- SIMULACIÓN DE LAS 10 OPERACIONES --------------------
def main():
    print("===== SISTEMA DE GESTIÓN CLIENTES, SERVICIOS Y RESERVAS =====")
    registrar_log("Inicio del sistema")

    # Operación 1: Cliente válido
    try:
        c1 = Cliente(1, "María Pérez", "maria@gmail.com", "3101234567")
        c1.validar_datos()
        print(c1.mostrar_informacion())
        registrar_log("Cliente 1 creado correctamente")
    except DatoInvalidoError as e:
        registrar_log(f"Error cliente 1: {e}")

    # Operación 2: Cliente inválido (correo malo)
    try:
        c2 = Cliente(2, "Juan Gómez", "juangmail.com", "3209876543")
        c2.validar_datos()
        print(c2.mostrar_informacion())
    except DatoInvalidoError as e:
        registrar_log(f"Error cliente 2: {e}")

    # Operación 3: Servicio Reserva Sala
    s1 = ReservaSala(101, "Reserva Sala")
    registrar_log(f"Servicio {s1.nombre} creado")

    # Operación 4: Servicio Alquiler Equipo
    s2 = AlquilerEquipo(102, "Alquiler Equipo")
    registrar_log(f"Servicio {s2.nombre} creado")

    # Operación 5: Servicio Asesoría
    s3 = AsesoriaEspecializada(103, "Asesoría Especializada")
    registrar_log(f"Servicio {s3.nombre} creado")

    # Operación 6: Reserva exitosa
    try:
        reserva1 = Reserva(c1, s1, 3)
        reserva1.confirmar_reserva()
        print(reserva1.procesar_reserva())
        registrar_log("Reserva 1 confirmada correctamente")
    except Exception as e:
        registrar_log(f"Error reserva 1: {e}")

    # Operación 7: Reserva fallida (duración negativa)
    try:
        duracion = -2
        if duracion <= 0:
            raise ReservaNoDisponibleError("La duración debe ser mayor a cero")
        reserva2 = Reserva(c1, s2, duracion)
        reserva2.confirmar_reserva()
    except ReservaNoDisponibleError as e:
        registrar_log(f"Error reserva 2: {e}")

    # Operación 8: Otra reserva exitosa
    reserva3 = Reserva(c1, s3, 2)
    reserva3.confirmar_reserva()
    print(reserva3.procesar_reserva())
    registrar_log("Reserva 3 confirmada")

    # Operación 9: Cancelar reserva
    reserva3.cancelar_reserva()
    print(reserva3.procesar_reserva())
    registrar_log("Reserva 3 cancelada")

    # Operación 10: Cliente con nombre vacío
    try:
        c3 = Cliente(3, "", "carlos@hotmail.com", "3157894561")
        c3.validar_datos()
    except DatoInvalidoError as e:
        registrar_log(f"Error cliente 3: {e}")

    registrar_log("Fin de la simulación de 10 operaciones")
    print("\n===== SIMULACIÓN FINALIZADA, REVISA EL ARCHIVO logs_sistema.txt =====")

if __name__ == "__main__":
    main()
