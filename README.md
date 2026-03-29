# Examen-T1
import java.time.LocalDate
public class PrestamoService {
    public String registrarPrestamo(String codigoPrestamo, String codigoLibro,
                                     String nombreUsuario,
                                     LocalDate fechaPrestamo,
                                     LocalDate fechaDevolucion) {

        if (codigoPrestamo.isEmpty() || codigoLibro.isEmpty() || nombreUsuario.isEmpty()
                || fechaPrestamo == null || fechaDevolucion == null) {
            return "Debe ingresar todos los datos requeridos";
        }

        if (!codigoPrestamo.matches("[A-Z]{2}\\d{4}")) {
            return "Ingrese un código de préstamo válido";
        }

        if (!codigoLibro.matches("[A-Za-z0-9]{5}")) {
            return "Ingrese un código de libro válido";
        }

import org.junit.jupiter.api.Test;
import java.time.LocalDate;
import static org.junit.jupiter.api.Assertions.*;

public class PrestamoServiceTest {

    PrestamoService service = new PrestamoService();

    @Test
    void testCodigoPrestamoInvalido() {
        String result = service.registrarPrestamo("123456", "A1234", "Juan",
                LocalDate.now(), LocalDate.now().plusDays(1));

        assertEquals("Ingrese un código de préstamo válido", result);
    }

    @Test
    void testCodigoLibroInvalido() {
        String result = service.registrarPrestamo("PR1234", "123",
                "Juan", LocalDate.now(), LocalDate.now().plusDays(1));

        assertEquals("Ingrese un código de libro válido", result);
    }

    @Test
    void testNombreUsuarioInvalido() {
        String result = service.registrarPrestamo("PR1234", "A1234", "Ana",
                LocalDate.now(), LocalDate.now().plusDays(1));

        assertEquals("El nombre del usuario debe tener al menos cuatro caracteres alfabéticos", result);
    }

    @Test
    void testFechaPrestamoInvalida() {
        String result = service.registrarPrestamo("PR1234", "A1234", "Juan",
                LocalDate.now().plusDays(1), LocalDate.now().plusDays(2));

        assertEquals("Ingrese una fecha de préstamo válida", result);
    }

    @Test
    void testFechaDevolucionInvalida() {
        String result = service.registrarPrestamo("PR1234", "A1234", "Juan",
                LocalDate.now(), LocalDate.now());

        assertEquals("La fecha de devolución debe ser posterior a la fecha de préstamo", result);
    }

    @Test
    void testPrestamoCorrecto() {
        String result = service.registrarPrestamo("PR1234", "A1234", "Juan",
                LocalDate.now(), LocalDate.now().plusDays(1));

        assertEquals("El préstamo ha sido registrado correctamente", result);
    }
}

<img width="426" height="262" alt="image" src="https://github.com/user-attachments/assets/15250dec-2c79-4416-8c70-e9b822f08e4b" />

<img width="447" height="241" alt="image" src="https://github.com/user-attachments/assets/52acba21-760e-4abd-ad67-0d8b556e46b8" />

INTERFACES
public interface ClienteRepository {
    boolean existeCliente(String clienteId);
    boolean estaActivo(String clienteId);
}

public interface ProductoRepository {
    boolean tieneStock(String productoId, int cantidad);
}

SERVICIO
import java.time.LocalDate;
import java.util.List;

public class OrdenService {

    ClienteRepository clienteRepo;
    ProductoRepository productoRepo;

    public OrdenService(ClienteRepository clienteRepo, ProductoRepository productoRepo) {
        this.clienteRepo = clienteRepo;
        this.productoRepo = productoRepo;
    }

    public String registrarOrden(String clienteId, List<String> productos) {

        if (!clienteRepo.existeCliente(clienteId) || !clienteRepo.estaActivo(clienteId)) {
            return "Cliente inválido";
        }

        for (String p : productos) {
            if (!productoRepo.tieneStock(p, 1)) {
                return "Sin stock";
            }
        }

        return "Orden registrada";
    }
}


TEST CON MOQUITO
import org.junit.jupiter.api.Test;
import static org.mockito.Mockito.*;
import java.util.List;
import static org.junit.jupiter.api.Assertions.*;

public class OrdenServiceTest {

    @Test
    void testClienteNoExiste() {
        ClienteRepository clienteRepo = mock(ClienteRepository.class);
        ProductoRepository productoRepo = mock(ProductoRepository.class);

        when(clienteRepo.existeCliente("C1")).thenReturn(false);

        OrdenService service = new OrdenService(clienteRepo, productoRepo);

        String result = service.registrarOrden("C1", List.of("P1"));

        assertEquals("Cliente inválido", result);
    }

    @Test
    void testProductoSinStock() {
        ClienteRepository clienteRepo = mock(ClienteRepository.class);
        ProductoRepository productoRepo = mock(ProductoRepository.class);

        when(clienteRepo.existeCliente("C1")).thenReturn(true);
        when(clienteRepo.estaActivo("C1")).thenReturn(true);
        when(productoRepo.tieneStock("P1", 1)).thenReturn(false);

        OrdenService service = new OrdenService(clienteRepo, productoRepo);

        String result = service.registrarOrden("C1", List.of("P1"));

        assertEquals("Sin stock", result);
    }
}


INDEPENDENCIAS
<dependencies>
    <!-- JUnit -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.10.0</version>
        <scope>test</scope>
    </dependency>

    <!-- Mockito -->
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-core</artifactId>
        <version>5.11.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>


testCodigoLibroInvalido()

testNombreUsuarioInvalido()

testFechaPrestamoInvalida()

testFechaDevolucionInvalida()4

testPrestamoCorrecto()


ClienteRepository
ProductoRepository
OrdenService

OrdenServiceTest

testClienteNoExiste()


