## Base's and Positional Notation

There are a lot of different number systems used, each serve their own purpose. They are defined by their "base" or number of digits and letters used to represent quantities. The most common number system that's used is base 10, or decimal. Base 10 is how we count and use numbers in our everyday life, where the numbers used are 0-9. So all numbers are represented using these 10 digits, hence the name base 10. 

There are other commonly used number systems that use a different base number of digits to represent the same number. The most common is probably binary. Binary only uses two digits (Base 2), (0-1), to represent all numbers. In base 10 each digit is based on a multiple of 10 where as binaries positional notation is based on multiples of 2. For each number system the value of each number place is different and thats what identifies its base. Base 10, multiples of 10. (1,10,100,1000). Base 2, multiples of 2 (1,2,4,8,16,32,64,128)

In base 10 the number 132 means there is one 100's, three 10's, and two 1's. In binary, the number 132 is written as 010000100, which means there are one 128, and one 4, which equals 132. This concept carries over and applies to all number systems, including those like hexadecimal which includes letters that represent numbers.

## Signed and Unsigned Numbers ???

Binary is used by computers to read and write information. A "word" has a defined bit length, (32 or 64). This is what a CPU processes at a time when reading the information. As technology and computing have progressed, the word length has generally increased from 32 to 64 bits. 

A 32 bit word has 32 digits, with the left most bit or digit being the most important and the right most bit being the least. 
These words are split into two categories, signed and unsigned. Unsigned words or numbers are always positive, while signed numbers could be either positive or negative. When the CPU is reading the bits, the left most bit is what identifies the number as being negative or positive. A "1" in the left most space determines that the number is negative and is also known as a "sign bit".

## ???
I'm struggling to understand Zero Extension and Sign Extension. It seems like zero extension is translating different word bit lengths by backfilling 0's to accommodate for the new bit length. I do not understand the sign extension at all.

## Thoughts

I orignally was pretty confused when reading about the number systems outside of base 10. I'm not sure if it was the specific reading or what, but I felt like it was hard to digest. I think the chart that shows the numbers broken down in the video explaining binary is what made everything make sense to me. It's hard for me to read about numbers and understand what's going on, it's much easier to see it and have it click that way. After I saw the chart I was fine, it made the other number systems make sense, once you understand the concept it isn't as hard to apply it to the other systems. Signed and unsigned numbers were a little weird, there are definitely still concepts in that reading that I dont understand, I mentioned them above. 

### Sources 

**Bases and Positional Notation**
* https://medium.com/coderscorner/number-systems-decimal-binary-octal-and-hexadecimal-5e567e55ab28
* https://medium.com/coderscorner/hexadecimal-notation-c696eb32328a
* https://www.youtube.com/watch?v=LpuPe81bc2w&ab_channel=Techquickie

**Signed and Unsigned Numbers**
* https://medium.com/coderscorner/signed-and-unsigned-numbers-c8cdc54bff87
* https://www.youtube.com/watch?v=lP4xtbFgmhQ&ab_channel=VirtualMemory
