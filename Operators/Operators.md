🔹 Arithmetic Operators:
    | Operator | Meaning        |
    | -------- | -------------- |
    | `+`      | Addition       |
    | `-`      | Subtraction    |
    | `*`      | Multiplication |
    | `/`      | Division       |
    | `//`     | Floor division |
    | `%`      | Modulus        |
    | `**`     | Power          |

🔹 Assignment Operators:
    x = 10
    x += 5   # x = x + 5
    x *= 2

🔹 Comparison Operators:
    | Operator | Meaning               |
    | -------- | --------------------- |
    | `==`     | Equal                 |
    | `!=`     | Not equal             |
    | `< >`    | Less / Greater        |
    | `<= >=`  | Less/Greater or equal |

🔹 Logical Operators:
    - and 
    - or
    - not
🔹 Bitwise Operators:
    | Operator | Meaning     |
    | -------- | ----------- |
    | `&`      | AND         |
    | `|`      | OR          | 
    | `^`      | XOR         |    
    | `~`      | NOT         |    
    | `<<`     | Left shift  |    
    | `>>`     | Right shift |    

🔹 Membership Operators:
    | Operator | Meaning        |
    | -------- | -------------- |
    | `in`     | Exists         |
    | `not in` | Does not exist |

🔹 Identity Operators:
    | Operator | Meaning          |
    | -------- | ---------------- |
    | `is`     | Same object      |
    | `is not` | Different object |

**Operator Precendce**
    ()
    **                      -> if same (right to left)
    ++  --   (unary)
    *  /  //  %             -> if same (left to right)
    +  -
    <<  >>
    &
    ^
    |
    ==  !=  >  <  >=  <=
    not
    and
    or

---------------------------------------------------

**Question 1 (Classic)**
    print(10 + 2 * 3)

    Step-by-step:
        * has higher precedence than +
        2 * 3 = 6
        10 + 6 = 16

    ✅ Output: 16
---------------------------------------------------
**Question 2 (Parentheses win)**
    print((10 + 2) * 3)

    Explanation:
        () executes first
        10 + 2 = 12
        12 * 3 = 36

    ✅ Output: 36
----------------------------------------------------
**Question 3 (Exponent vs multiply)**
    print(2 * 3 ** 2)

    Explanation:
        ** has higher precedence than *
        3 ** 2 = 9
        2 * 9 = 18

    ✅ Output: 18
---------------------------------------------------
**Question 4 (Right-to-left associativity)**
    print(2 ** 3 ** 2)

    Explanation:
        ** is right associative
        Evaluated as:
            2 ** (3 ** 2)
            3 ** 2 = 9
            2 ** 9 = 512

    ✅ Output:  512
---------------------------------------------------
**Question 5 (Unary minus surprise)**
`    print(-2 ** 2)

    Explanation:
        ** executes before unary -
        Evaluated as:
            -(2 ** 2)
            2 ** 2 = 4
            -4

    ✅ Output:  -4

    If you want +4:
    print((-2) ** 2)
---------------------------------------------------

**Question 6 (Division family)**
    print(10 / 3 * 3)

    Explanation:
        / and * have same precedence
        Evaluated left to right
        10 / 3 = 3.333...
        3.333... * 3 = 10.0
    ✅ Output: 10.0
---------------------------------------------------
**Question 7 (Floor division vs multiply)**
    print(10 // 3 * 3)

    Explanation:
        // and * same precedence
        Left to right
        10 // 3 = 3
        3 * 3 = 9

✅ Output: 9
---------------------------------------------------
**Question 8 (Modulo confusion)**
    print(10 + 6 % 4)

    Explanation:
        % before +
        6 % 4 = 2
        10 + 2 = 12

    ✅ Output: 12
---------------------------------------------------
**Question 9 (Comparison chaining)**
    print(3 < 5 < 7)

    Explanation:
        Python evaluates as:
            3 < 5 and 5 < 7

    ✅ Output:  True
---------------------------------------------------
**Question 10 (Logical precedence)**
print(True or False and False)

    Explanation:
    and has higher precedence than or
    Evaluated as:
        True or (False and False)
        False and False → False
        True or False → True

✅ Output: True
---------------------------------------------------
**Question 11 (not vs ==)**
    print(not 5 == 5)

    Explanation:
        == before not
        5 == 5 → True
        not True → False
    ✅ Output:  False
---------------------------------------------------
**Question 12 (Bitwise precedence trap)**
    print(5 & 3 == 1)

    Explanation:
        & before ==
        5 & 3 = 1
        1 == 1 → True

    ✅ Output: True
---------------------------------------------------
**Question 13 (Boolean + arithmetic)**
    print(True + False * 10)

    Explanation:
        False * 10 = 0
        True + 0 = 1
        (True = 1, False = 0)

    ✅ Output: 1
---------------------------------------------------
**Question 14 (Weird but common)**
    print(0 or 5 and 3)
    Explanation:
        and first → 5 and 3 = 3
        0 or 3 = 3

✅ Output: 3
---------------------------------------------------
