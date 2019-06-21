i. Password File Generation

The function void addUser() takes in a unique user ID and password, and hands off these values to the MD5 algorithm.  In detail, we get the user ID from user input and check if it is unique in the password file.  While the user ID is not unique, the user is notified and a unique user ID is again requested.  The user is then prompted for a password to be entered twice.  While these two input passwords are not equal to each other, the user will be prompted to enter a password twice.  Once the system has a unique user ID and password entered correctly twice, these values are input parameters for the saveUser function.

The function bool uniqueID() checks if a user ID input from the terminal is not already in the password file.  The function uniqueID() opens the password file, and reads through each line to attempt to find the user ID that was entered to the terminal.  If the user ID is found in the list, its position is set to the pos variable.  If the pos variable is not equal to -1, the user ID is not unique and the function returns false, otherwise the user ID is unique and the function returns true.

The function void saveUser() takes the user ID and password from addUser() as input parameters.  The function saveUser() generates a random alphanumeric salt value as well. The salt value and password are input to our MD5 hash algorithm.  The function saveUser() then opens the password file.  The username, salt value, and output from the MD5 algorithm are then saved to the password file on a single line and each of the three items on the line are separated by the ‘$’ character.

The function string generateSaltValue() generates a 48 bit random alphanumeric salt value which is returned.  An array of all possible alphanumeric characters is initialized and an empty string is initialized as the current salt value.  An integer index is set to 0.  While this index is less than the preset salt value length, a random alphanumeric character is appended to the current salt value.  The end of the salt string is set to null, and the salt value is returned.

ii. Password Verification

The function void verifyPassword() verifies a password associated with a user ID.  While the input user ID is not unique, the function requests a unique user ID.  The function then gets a password from the user input to the terminal.  The variable pwdline is set to the salt and hash value from the password file.  The variable pwdline is then parsed, and the variable salt is set to the parsed salt value from the password file, and the variable savedHash is set to the parsed hash value from the password file.  The variable salt and the terminal input password are then run through the MD5 algorithm.  The output from the run of the MD5 algorithm as well as the variable savedHash are printed.  If these two values are equal, the terminal indicates that the password is verified, otherwise the terminal notifies the user that the password is incorrect.

The function string getUserInfo() finds a user ID and its corresponding salt value and password hash code in the password file.  The function opens the password file, and while there are more lines to be read in the file, the pos variable is set to where the user ID was found.  If the user ID was not found, the function breaks out of the while loop, otherwise the pos variable is returned.

The function void parseUserInfo() splits a string into the user ID, salt value, and password hash code components.  The function takes in an array to hold parsed data and a string to hold all of the data.  Variables last, next, and I are set to 0.  While next is not null, token is set to first token of the string.  The data in the array at index i is set to the token.  The variable last is set to next + 1.  Then, the index I is incremented.  After the end of the while loop, the data in the array at index I is set to the last token of the string.
	
iii. Main MD5 Algorithm

This function performs an implementation of the MD5 crypt algorithm on a message.  The input string must already be defined, and the output is a hexadecimal string.  Buffers A, B, C, and D are respectively set to state[0], state[1], state[2], and state[3].  The function pad_message(message) is set to the variable paddedMessage.  The function digestMessage() is then called.  The array T is initialized.  An index variable I is set to 0.  While the index variablel I is less than 1000, the function process_message() is called, and the index variable I is incremented.  After this 1000 iteration loop ends, the function uint_to_uchar() is called.  The hashCode(digest) function returns the value which is set to hashedMessage.  The md5() function then returns the hashedMessage value.
	
iv. Functions Within MD5 Algorithm

The function void uint_to_uchar() converts an unsigned integer into an unsigned char.  The input for this function are two arrays that have already been loaded with values.  Index variables I and J are set to 0.  While J is less than 16, set digest[J] to the first byte of state[I], set digest[J+1] to the second byte of state[I], set digest[J+2] to the third byte of state[I], and set digest[J+3] to the fourth byte of state[I].  The index variable I is then incremented, and J is incremented by four.

The function string hashCode() converts a character array to a hexadecimal hash code.  The input is an already-loaded array of values of the unsigned char type.  This function returns a 32 character hexadecimal hash code.  A buffer array is first initialized, and an index variable I is set to 0.  While the index variable I is less than 16, the hexadecimal value of digest[I] is stored in the buffer, and the index variable I is incremented.  After the while loop, the last value of the buffer is set to null, and the buffer is returned as a string.

The function void process_message() processes the message into four rounds of transformations.  The function takes in three unsigned int arrays which must already be loaded with values.  Four buffers A, B, C, and D are set respectively to a, b, c, and d.  A complex series of four operations are performed, each having 16 steps and are described as follows:
Perform operation a = b + ((a + F(b, c, d) + x[k] + t[i]) << s)

FF(a, b, c, d, 0, 7, 1);
FF(d, a, b, c, 1, 12, 2);
FF(c, d, a, b, 2, 17, 3);
FF(b, c, d, a, 3, 22, 4);
FF(a, b, c, d, 4, 7, 5);
FF(d, a, b, c, 5, 12, 6);
FF(c, d, a, b, 6, 17, 7);
FF(b, c, d, a, 7, 22, 8);
FF(a, b, c, d, 8, 7, 9);
FF(d, a, b, c, 9, 12, 10);
FF(c, d, a, b, 10, 17, 11);
FF(b, c, d, a, 11, 22, 12);
FF(a, b, c, d, 12, 7, 13);
FF(d, a, b, c, 13, 12, 14);
FF(c, d, a, b, 14, 17, 15);
FF(b, c, d, a, 15, 22, 16);

Perform operation a = b + ((a + G(b, c, d) + x[k] + t[i]) << s)

GG(a, b, c, d, 1, 5, 17);
GG(d, a, b, c, 6, 9, 18);
GG(c, d, a, b, 11, 14, 19);
GG(b, c, d, a, 0, 20, 20);
GG(a, b, c, d, 5, 5, 21);
GG(d, a, b, c, 10, 9, 22);
GG(c, d, a, b, 15, 14, 23);
GG(b, c, d, a, 4, 20, 24);
GG(a, b, c, d, 9, 5, 25);
GG(d, a, b, c, 14, 9, 26);
GG(c, d, a, b, 3, 14, 27);
GG(b, c, d, a, 8, 20, 28);
GG(a, b, c, d, 13, 5, 29);
GG(d, a, b, c, 2, 9, 30);
GG(c, d, a, b, 7, 14, 31);
GG(b, c, d, a, 12, 20, 32);

Perform operation a = b + ((a + H(b, c, d) + x[k] + t[i]) << s)

HH(a, b, c, d, 5, 4, 33);
HH(d, a, b, c, 8, 11, 34);
HH(c, d, a, b, 11, 16, 35);
HH(b, c, d, a, 14, 23, 36);
HH(a, b, c, d, 1, 4, 37);
HH(d, a, b, c, 4, 11, 38);
HH(c, d, a, b, 7, 16, 39);
HH(b, c, d, a, 10, 23, 40);
HH(a, b, c, d, 13, 4, 41);
HH(d, a, b, c, 0, 11, 42);
HH(c, d, a, b, 3, 16, 43);
HH(b, c, d, a, 6, 23, 44);
HH(a, b, c, d, 9, 4, 45);
HH(d, a, b, c, 12, 11, 46);
HH(c, d, a, b, 15, 16, 47);
HH(b, c, d, a, 2, 23, 48);

Perform operation a = b + ((a + I(b, c, d) + x[k] + t[i]) << s)

II(a, b, c, d, 0, 6, 49);
II(d, a, b, c, 7, 10, 50);
II(c, d, a, b, 14, 15, 51);
II(b, c, d, a, 5, 21, 52);
II(a, b, c, d, 12, 6, 53);
II(d, a, b, c, 3, 10, 54);
II(c, d, a, b, 10, 15, 55);
II(b, c, d, a, 1, 21, 56);
II(a, b, c, d, 8, 6, 57);
II(d, a, b, c, 15, 10, 58);
II(c, d, a, b, 6, 15, 59);
II(b, c, d, a, 13, 21, 60);
II(a, b, c, d, 4, 6, 61);
II(d, a, b, c, 11, 10, 62);
II(c, d, a, b, 2, 15, 63);
II(b, c, d, a, 9, 21, 64);

After all of these operations, A+a is set to A, B+b is set to B, C+c is set to C, and D+d is set to D.

The function string pad_message() pads a string message.  The message must already be defined and the function returns a binary string of the padded message.  An index variable I is set to 0.  While I is less than the message length, the binary representation at index I is appended to the binary string, and the index variable I is incremented until the while loop is exited.  If the binary string is less than the message length, the binary string is padded with a 1.  An index variable I is set to 0, and while I is less than the message length, the binary message is padded with a 0 and the index variable I is incremented.  The size of the message multiplied by 8 is set to the variable m.  The variable bitLength is set as the length of the binary message.  The binary message has the bitLength added to it, and is then returned by the function.

The function void digestMessage() turns the binary message into 16 32-bit words.  The function takes in a string and two arrays as parameters.  The string array must already be loaded and the message should be in binary.  Variables index and I are both set to 0.  A series of operations take place while I is less than 16: While J is less than 32, set M[I] + binMessage[index] to M[I], then increment both index and J, thus ending the inner while loop.  The variable I is then incremented.  After the outer loop finishes, another begins.  An index variable I is set to 0.  While I is less than 16, M[I] is set to stream, which is then set to X[I], and I is then incremented.

The function unsigned int F() performs bitwise operations on three 32-bit words, these 32-bit words being input to the function.  All three words must be initialized, and the function returns a single 32-bit word.  This function returns the result of the logical operation (x AND y) OR (NOT x AND z)
The function unsigned int G() performs bitwise operations on three 32-bit words, these 32-bit words being input to the function.  All three words must be initialized, and the function returns a single 32-bit word.  This function returns the result of the logical operation (x AND z) OR (y AND NOT z)

The function unsigned int H() performs bitwise operations on three 32-bit words, these 32-bit words being input to the function.  All three words must be initialized, and the function returns a single 32-bit word.  This function returns the result of the logical operation (x XOR y XOR z)
The function unsigned int I() performs bitwise operations on three 32-bit words, these 32-bit words being input to the function.  All three words must be initialized, and the function returns a single 32-bit word.  This function returns the result of the logical operation (y XOR (x OR NOT z))

The function void FF() takes in 4 32-bit words, 3 integers, and 2 arrays.  All 4 words must be initialized and the two arrays must be already loaded with values.  This function sets a to b + ((a + F(b, c, d) + x[k] + t[i]) << s).

The function void GG() takes in 4 32-bit words, 3 integers, and 2 arrays.  All 4 words must be initialized and the two arrays must be already loaded with values.  This function sets a to b + ((a + G(b, c, d) + x[k] + t[i]) << s).

The function void HH() takes in 4 32-bit words, 3 integers, and 2 arrays.  All 4 words must be initialized and the two arrays must be already loaded with values.  This function sets a to b + ((a + H(b, c, d) + x[k] + t[i]) << s).

The function void II() takes in 4 32-bit words, 3 integers, and 2 arrays.  All 4 words must be initialized and the two arrays must be already loaded with values.  This function sets a to b + ((a + I(b, c, d) + x[k] + t[i]) << s).