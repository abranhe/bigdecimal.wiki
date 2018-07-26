# Multiplication

> Multiplication between two BigDecimal numbers

```java
public static BigDecimal multiply(BigDecimal x, BigDecimal y);
```

**Parameters:**
  - **x** - Big decimal number
  - **y** - Big decimal number

**Returns:**

Multiplication of `x` times `y`

# Example

```java
import com.abranhe.bigdecimal.Operations;
import java.math.BigDecimal;

public static void main(String[] args){

        BigDecimal x = new BigDecimal("124567890.0987654321");
        BigDecimal y = new BigDecimal("987654321.123456789");

        System.out.println(Operations.multiply(x, y));
        //=> 123030014929277547.5030955772112635269
}
```