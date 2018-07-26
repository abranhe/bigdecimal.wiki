# Subtraction

> Add two BigDecimal numbers

```java
public static BigDecimal subtract(BigDecimal x, BigDecimal y);
```

**Parameters:**
  - **x** - Big decimal number
  - **y** - Big decimal number

**Returns:**

Subtraction of `x` minus `y`

# Example

```java
import com.abranhe.bigdecimal.Operations;
import java.math.BigDecimal;

public static void main(String[] args){

        BigDecimal x = new BigDecimal("124567890.0987654321");
        BigDecimal y = new BigDecimal("987654321.123456789");

        System.out.println(Operations.subtract(x, y));
        //=> -863086431.0246913569
}
```