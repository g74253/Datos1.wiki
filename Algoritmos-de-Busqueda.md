## Binary Search:
Finds a number in a sorted array.
Compares input element with the middle of the array.If the input element matches, return the index to that element.
Otherwise, runs the algorithm with the right or left subarray, depending if the input key is greater or less than the middle element. Array must be sorted.
Dificultad: O(log(n))
`// Java implementation of recursive Binary Search 
class BinarySearch { 
    // Returns index of x if it is present in arr[l.. 
    // r], else return -1 
    int binarySearch(int arr[], int l, int r, int x) 
    { 
        if (r >= l) { 
            int mid = l + (r - l) / 2; 
  
            // If the element is present at the 
            // middle itself 
            if (arr[mid] == x) 
                return mid; 
  
            // If element is smaller than mid, then 
            // it can only be present in left subarray 
            if (arr[mid] > x) 
                return binarySearch(arr, l, mid - 1, x); 
  
            // Else the element can only be present 
            // in right subarray 
            return binarySearch(arr, mid + 1, r, x); 
        } 
  
        // We reach here when element is not present 
        // in array 
        return -1; 
    } 
  
    // Driver method to test above 
    public static void main(String args[]) 
    { 
        BinarySearch ob = new BinarySearch(); 
        int arr[] = { 2, 3, 4, 10, 40 }; 
        int n = arr.length; 
        int x = 10; 
        int result = ob.binarySearch(arr, 0, n - 1, x); 
        if (result == -1) 
            System.out.println("Element not present"); 
        else
            System.out.println("Element found at index " + result); 
    } 
}`

## Hashing:
Produces a hash value to acess data.
Hash value: Is a number generated from a string text.

It is a fast search method. Hash function allows find and ssing an index to a key value. It can map several keys to the same index.Each slot is called a bucket. Transforms keys to indexes.

Collisions are unavoidable. 
Happens when:
wrong choice of hash function.
Two or more items with the same index.