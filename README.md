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
