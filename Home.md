# Jabref Test coverage 
 A cobertura de teste foi feita na classe EntryTypeFactory no metodo public static boolean isEqualNameAndFieldBased.

## Tabela multiplas condições
| D 	| Condição 	| Situação pra True 	| Situação pra False 	|
|---	|---	|---	|---	|
| 25 	| type1 == null 	| type1 == null 	|  type1 != null 	|
| 25 	| type2 == null 	| type2 == null 	| type2 != null 	|
| 27 	| type1 == null 	| type1 != null 	| type1 == null 	|
| 27 	| type2 == null 	| type2 != null 	| type2 == null 	|

***

## codigo elaborado:

```
package org.jabref.model.entry.types;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.Locale;
import java.util.Objects;

import org.jabref.model.entry.BibEntryType;
class EntryTypeFactoryTest {
    private static final EntryType CUSTOM_TYPE = new UnknownEntryType("customType");
    //Class and entry for the class
    private EntryTypeFactory entryType;
    private BibEntryType entry;


    @BeforeEach
    public void setup(){
        entryType = new EntryTypeFactory();
        entry = new BibEntryType(CUSTOM_TYPE, List.of(new BibField(StandardField.AUTHOR, FieldPriority.IMPORTANT)),
                Collections.emptySet());
    }

    @Test
    public void testeDoisNulls() {
        boolean RetornoFeito = entryType.isEqualNameAndFieldBased(null, null);
        assertEquals(true, RetornoFeito);
    }

    @Test
    public void TesteUmNull() {
        boolean RetornoFeito = entryType.isEqualNameAndFieldBased(null, entry);
        assertEquals(false, RetornoFeito);
    }

    @Test
    public void testeUmNullInv() {
        boolean RetornoFeito = entryType.isEqualNameAndFieldBased(entry, null);
        assertEquals(false, RetornoFeito);
    }

    @Test
    public void testeUmNullTrue() {
        boolean RetornoFeito = entryType.isEqualNameAndFieldBased(entry, entry);
        assertEquals(Objects.equals(entry.getType(), entry.getType())
                && Objects.equals(entry.getRequiredFields(), entry.getRequiredFields())
                && Objects.equals(entry.getOptionalFields(), entry.getOptionalFields())
                && Objects.equals(entry.getSecondaryOptionalFields(), entry.getSecondaryOptionalFields()), RetornoFeito);
    }

```
