# PhoneNumberLetters
- write a paragraph explaining the problem
- how you solved it
- potential problems
 - alternative solutions
- do this in markdown
---

        The problem was to convert the letters on a phone's number button, to the number on the button. So, the letters 'a', 'b', and 'c' should convert to 1; 'd', 'e', and 'f' should convert to 2, ect.
        First, I wrote down all
         the whole lowercase alphabet on paper along with the ASCII values. Next, I divided them into groups based on the phone's number button they belong to. Next I made a function called LetToNum, which returns an int based on the ASCII value of the character passed in its argument, using the formula, ((x - 97) / 3) + 1, where 'x' represents the ASCII value of the letter.
        Next, I made another function that returns an int pointer pointing to a dynamically allocated integer array, which contains the values converted using the LetToNum function.
        Some problems I ran into were that the LetToNum function would convert any character passed into its argument. To solve that, I used ternary operators to make it only convert the character only if if it represented a number, or lowercase letter.