1. Given an array of distinct integer values, count the number of pairs of integers that have difference k. For example, given the array {1, 7, 5, 9, 2, 12, 3} and the difference k = 2, there are four pairs with difference 2: (1, 3), (3, 5), (5, 7), (7, 9).
    <details> 
    <summary>Show Answer</summary>
    ```
    Code here
    ```
    </details>
2. Print all positive integer solution to the equation a^3 + b^3 = c^3 + d^3 where a,b,c, and d are integers between 1 and 1000.
3. A ransom note can be formed by cutting words out of a magazine to form a new
sentence. How would you figure out if a ransom note (represented as a string) can be formed
from a given magazine (string)?
4. Design an algorithm to print all permutations of a string. For simplicity, assume all characters are unique.
5. Numbers are randomly generated and stored into an (expanding) array. How would
you keep track ofthe median?
6. Given two sorted arrays, find the number of elements in common. The arrays are the same length
and each has all distinct elements.

    | Array | 1  | 2  | 3  | 4  | 5  | 6  | 7  |
    |-------|----|----|----|----|----|----|----|
    | A     | 13 | 27 | 35 | 40 | 49 | 55 | 59 |
    | B     | 17 | 35 | 39 | 40 | 55 | 58 | 60 |

7. Implement an algorithm to determine if a string has all unique characters.  What if you cannot use additional data structures?
8.Check Permutation: Given two strings, write a method to decide if one is a permutation of the
other.
    <details> 
    <summary>Show Answer</summary>
    ```
    import java.util.Arrays;
    
    class PermutationCheck {
    
        public static boolean Brute (String s1, String s2) {
                char[] c1 = s1.toCharArray();
                char[] c2 = s2.toCharArray();
    
                // Loop C1
                for (int i=0; i<c1.length; i++) {
                        // Check c2
                        for (int j=0; j<c2.length; j++) {
                                // Find Match
                                if (c1[i] == c2[j]) {
                                        // Remove Character
                                        c2[j] = '\0';
                                        break;
                                }
                                // Not Found
                                if (j == c2.length)
                                        return false;
                        }
                }
                return true;
        }
    
        public static boolean Sort (String s1, String s2) {
                // Create Arrays
                char[] c1 = s1.toCharArray();
                char[] c2 = s2.toCharArray();
    
                // Check Size
                if (c1.length != c2.length)
                        return false;
    
                // Sort
                Arrays.sort(c1);
                Arrays.sort(c2);
                // Check
                for (int i=0; i<c1.length; i++)
                        if (c1[i] != c2[i])
                                return false;
    
                return true;
        }
    
    
        public static void main( String[] args ) {
                String s1 = "example e";
                String s2 = "meeple xa";
    
                System.out.println("Brute O(N^2)    : " + Brute(s1, s2));
                System.out.println("Sort  O(N log N): " + Sort(s1, s2));
        }
    }
    ```
    </details>
9. 