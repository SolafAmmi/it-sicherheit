if(kaffeeprodukte == null) {
    throw new IllegalArgumentException("Fehler");
}

package business;

import static org.junit.jupiter.api.Assertions.*;
import org.junit.jupiter.api.Test;

class CafeTest {

    @Test
    void test() {
        Cafe cafe = new Cafe(
            "Cafe Extrablatt",
            "Bochum",
            "Cafe am Rathaus",
            "true",
            new String[]{"Cappuccino", "Espresso"}
        );

        assertTrue(() -> cafe.getName().equals("Cafe Extrablatt"));
    }

    @Test
    void test2() {
        Throwable exc = assertThrows(IllegalArgumentException.class,
            () -> new Cafe(
                "Cafe Extrablatt",
                "Bochum",
                "Cafe am Rathaus",
                "true",
                null
            )
        );
    }
}
