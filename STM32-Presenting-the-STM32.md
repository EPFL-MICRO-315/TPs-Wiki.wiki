# Bitwise operations
## Principal Logic Operator
- `&`: Perform a bitwise (bit by bit) logic **AND** operation between two values, e.g:
  ```c
  uint8_t out = (0b11110000 & 0b00111100); //out = 0b00110000
  ```
- `|`: Perform a bitwise (bit by bit) logic **OR** operation between two values, e.g:
  ```c
  uint8_t out = (0b11110000 | 0b00111100); //out = 0b11111100
  ```
- `^`: Perform a bitwise (bit by bit) logic **XOR** operation between two values, e.g:
  ```c
  uint8_t out = (0b11110000 ^ 0b00111100); //out = 0b11001100
  ```
- `<<`: Perform a **left shift** on a value (shift every to the left x times), e.g:
  ```c
  uint8_t out = (0b00111100 << 3); //out = 0b11100000
  ```
- `>>`: Perform a **right shift** on a value (shift every to the right x times), e.g:
  ```c
  uint8_t out = (0b00111100 >> 3); //out = 0b00000111
  ```
- `~`: Perform a **NOT** operation on a value (switch 0 and 1), e.g:
  ```c
  uint8_t out = ~0b10100110; //out = 0b01011001
  ```

## Common case of logic operations
- Clear (set bit to 0) the n'th bit from the right in the `r` register, won't affect other bits: 
  ```c
  uint8_t r &= ~(1 << n);
  ```
- Set(set bit to 1) the n'th bit from the right in the `r` register, won't affect other bits: 
  ```c
  uint8_t r |= (1 << n);
  ```
- Clear a set of bits in the `r` register: 
  ```c
  uint8_t r = r & ~0b11001110; //r = 0bxx00xxx0
  uint8_t r &= ~0b11001110; //same as above
  ```
- Insert a set of bits in the `register` at the third position from the right
  ```code
  uint8_t r |= (101 << 3); //r = 0bxx1x1xxx
  ```