# laboratorio-los-sabios
ayuda a saber que máquina está disponible para usar 
// Actividad: Lista de objetos en C++
// Caso: Laboratorio de informática del Centro Educativo Los Sabios
// Autor: Adriel Josué Inirio Reyes (2026-1967)

#include <iostream>
#include <string>
#include <vector>

using namespace std;

class Computadora {
private:
    string codigo;
    string marca;
    int memoriaRAM;
    bool disponible;
    bool danada;

public:
    // Constructor: todo equipo inicia disponible y sin daños
    Computadora(string codigo, string marca, int memoriaRAM) {
        this->codigo = codigo;
        this->marca = marca;
        this->memoriaRAM = 1;          // valor seguro por defecto
        setMemoriaRAM(memoriaRAM);     // valida que sea mayor que cero
        disponible = true;
        danada = false;
    }

    // Getters
    string getCodigo() const { return codigo; }
    string getMarca() const { return marca; }
    int getMemoriaRAM() const { return memoriaRAM; }
    bool getDisponible() const { return disponible; }
    bool getDanada() const { return danada; }

    // Setters
    void setCodigo(string nuevoCodigo) { codigo = nuevoCodigo; }
    void setMarca(string nuevaMarca) { marca = nuevaMarca; }
    bool setMemoriaRAM(int nuevaRAM) {
        if (nuevaRAM > 0) {
            memoriaRAM = nuevaRAM;
            return true;
        }
        cout << "Error: la RAM debe ser mayor que cero." << endl;
        return false;
    }
    void setDisponible(bool valor) { disponible = valor; }
    void setDanada(bool valor) { danada = valor; }

    // Solo equipos disponibles y sin daños
    void asignar() {
        if (danada) {
            cout << "No se puede asignar: el equipo esta danado." << endl;
        } else if (!disponible) {
            cout << "No se puede asignar: el equipo ya esta ocupado." << endl;
        } else {
            disponible = false;
            cout << "Equipo " << codigo << " asignado correctamente." << endl;
        }
    }

    // Solo equipos ocupados
    void liberar() {
        if (disponible) {
            cout << "No se puede liberar: el equipo no esta ocupado." << endl;
        } else {
            disponible = true;
            cout << "Equipo " << codigo << " liberado correctamente." << endl;
        }
    }

    void reportarDano() {
        if (danada) {
            cout << "El equipo ya estaba reportado como danado." << endl;
        } else {
            danada = true;
            disponible = false;   // un equipo danado no puede usarse
            cout << "Dano reportado en el equipo " << codigo << "." << endl;
        }
    }

    void reparar() {
        if (!danada) {
            cout << "No se puede reparar: el equipo no esta danado." << endl;
        } else {
            danada = false;
            disponible = true;
            cout << "Equipo " << codigo << " reparado y disponible." << endl;
        }
    }

    void mostrarInformacion() const {
        string estado;
        if (danada) {
            estado = "Danado";
        } else if (disponible) {
            estado = "Disponible";
        } else {
            estado = "Ocupado";
        }
        cout << "Codigo: " << codigo
             << " | Marca: " << marca
             << " | RAM: " << memoriaRAM << " GB"
             << " | Estado: " << estado << endl;
    }
};

// Lee un entero validando la entrada
int leerEntero(const string& mensaje) {
    int valor;
    cout << mensaje;
    while (!(cin >> valor)) {
        cin.clear();
        cin.ignore(1000, '\n');
        cout << "Entrada invalida. Intente de nuevo: ";
    }
    cin.ignore(1000, '\n');
    return valor;
}

// Pide los datos de una computadora y la crea
Computadora registrarComputadora(int numero) {
    string codigo, marca;
    int ram;

    cout << "\n--- Equipo " << numero << " ---" << endl;
    cout << "Codigo: ";
    getline(cin, codigo);
    cout << "Marca: ";
    getline(cin, marca);
    ram = leerEntero("Memoria RAM (GB): ");
    while (ram <= 0) {
        cout << "Error: la RAM debe ser mayor que cero." << endl;
        ram = leerEntero("Memoria RAM (GB): ");
    }
    return Computadora(codigo, marca, ram);
}

void mostrarTodos(const vector<Computadora>& equipos) {
    cout << "\n===== LISTA DE EQUIPOS =====" << endl;
    for (size_t i = 0; i < equipos.size(); i++) {
        cout << (i + 1) << ". ";
        equipos[i].mostrarInformacion();
    }
}

void menuEquipo(Computadora& equipo) {
    int opcion;
    do {
        cout << "\n--- Equipo seleccionado: " << equipo.getCodigo() << " ---" << endl;
        cout << "1. Asignar" << endl;
        cout << "2. Liberar" << endl;
        cout << "3. Reportar dano" << endl;
        cout << "4. Reparar" << endl;
        cout << "5. Mostrar informacion" << endl;
        cout << "6. Volver al menu principal" << endl;
        opcion = leerEntero("Opcion: ");

        if (opcion == 1) {
            equipo.asignar();
        } else if (opcion == 2) {
            equipo.liberar();
        } else if (opcion == 3) {
            equipo.reportarDano();
        } else if (opcion == 4) {
            equipo.reparar();
        } else if (opcion == 5) {
            equipo.mostrarInformacion();
        } else if (opcion != 6) {
            cout << "Opcion invalida." << endl;
        }
    } while (opcion != 6);
}

int main() {
    vector<Computadora> equipos;

    cout << "=== LABORATORIO DE INFORMATICA - CENTRO EDUCATIVO LOS SABIOS ===" << endl;
    cout << "Registre al menos 3 equipos." << endl;

    // Registro inicial de 3 equipos con datos por teclado
    for (int i = 1; i <= 3; i++) {
        equipos.push_back(registrarComputadora(i));
    }

    int opcion;
    do {
        cout << "\n===== MENU PRINCIPAL =====" << endl;
        cout << "1. Elegir un equipo y operar" << endl;
        cout << "2. Mostrar todos los equipos" << endl;
        cout << "3. Registrar otro equipo" << endl;
        cout << "4. Salir" << endl;
        opcion = leerEntero("Opcion: ");

        if (opcion == 1) {
            mostrarTodos(equipos);
            int numero = leerEntero("Numero del equipo: ");
            if (numero >= 1 && numero <= (int)equipos.size()) {
                menuEquipo(equipos[numero - 1]);
            } else {
                cout << "Equipo no valido." << endl;
            }
        } else if (opcion == 2) {
            mostrarTodos(equipos);
        } else if (opcion == 3) {
            equipos.push_back(registrarComputadora((int)equipos.size() + 1));
        } else if (opcion == 4) {
            cout << "Saliendo del programa. Hasta luego." << endl;
        } else {
            cout << "Opcion invalida." << endl;
        }
    } while (opcion != 4);

    return 0;
}
