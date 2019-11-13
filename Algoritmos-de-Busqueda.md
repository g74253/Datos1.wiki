# Binary Search:
Is a search algorithm that finds the position of a number in a sorted array.Compares input element with the middle of the array. If they are not equal, the half in which the input element cannot lie is eliminated and the search continues on the remaining half, again taking the middle element to compare to the input element, and repeating this until the input element matches. If the search ends with the remaining half being empty, the input element is not in the array.

Difficulty: O(log(n))


`// Java implementation of recursive Binary Search 
class BinarySearch { 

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

# Hashing:
Is a data structure that uses Hash function which is used to map a given value with a particular key for faster access of elements. The Hash function produces a hash value to acess data and allows to find and assing an index to a key value.
Hash value: Is a number generated from a string text.

### Features:
* It is a fast search method.
* It can map several keys to the same index.Each slot is called a bucket. 
* Transforms keys to indexes.

### Collisions are unavoidable and happens when:
* Wrong choice of hash function.
* Two or more items with the same index.