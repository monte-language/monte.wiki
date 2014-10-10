Problem statement: **Networking is hard. How does Monte effectively provide networking primitives?**

The rules:

1. Networking is unsafe. Therefore, it must conform to the principle of least privilege.
1. Networking can block. However, Monte forbids blocking during turns. Therefore, all blocking networking must occur between turns, never during turns.