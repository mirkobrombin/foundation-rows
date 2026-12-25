# rows

Values, rows and tables as databases give and take them, for Foundation programs and for packages that speak to databases. The
clients `postgres` and `mysql` answer with it, so that a program reads all of them alike.

- `Value` holds what stands in one field: nothing, a bool, a whole number, a real number, a text or bytes.
- `Of` starts a row, and `Text`, `Integer`, `Real`, `Bool`, `Data` and `Null` add to it in a chain.
- `Table` holds rows with the same columns. `Text`, `Integer`, `Real`, `Bool` and `Data` read a field by its row and the name
  of its column, and give nothing when it is `Null`. `At` and `Row` go by place.
- `NewTable` and `Named` make a table, `Add` and `Push` fill it, and `Append` joins two.

A whole number can be read as a real one, and as a bool where a database knows no others. Every value but `Null` can be read as
text. Nothing else is converted.

## Use

```
dependency rows ^0.1.0 registry foundation
```

```foundation
import rows

fn total(orders rows.Table) i64 {
    var sum i64 = 0
    var row usize = 0
    while row < orders.Len() {
        match orders.Integer(row, "price") {
            Some(price): {
                sum += price
            }
            None: {}
        }
        row += 1
    }
    sum
}

fn main() i32 {
    var orders = rows.Named(["name", "price"])
    orders.Add(rows.Of().Text("tea").Integer(4))
    orders.Add(rows.Of().Text("gift").Null())
    if total(orders) != 4 return 1
    0
}
```

## License

MIT OR Apache-2.0.
