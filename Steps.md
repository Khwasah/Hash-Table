A hash table is a data structure that stores key-value pairs.
A hash table works by taking the key as an input and then hashing this key according to a specific hashing function.

1 - Define a HashTable class.
2. When a new instance of the HashTable class is created, its collection attribute should be initialized to an empty dictionary.
3. The HashTable class should have a hash method.
4. The hash method should take a string as a parameter.
5. The hash method should take a string as its argument and return the sum of the Unicode code points of each character in the string.
6. The HashTable class should have an add method.
7. The add method should take a key and value as parameters.
8. The HashTable class should have a remove method.
9. The remove method should take a key as a parameter.
10. When you try to remove a key that does not exist in the collection, it should not raise an error or remove anything.
11. If multiple keys hash to the same index, the remove method should only delete the specific key-value pair and not the entire dictionary at that index.
12. The HashTable class should have a lookup method.
13. The lookup method should take a key as the parameter.
14. For a hash table ht, ht.hash('golf') should return 424.
15. Calling ht.add('golf', 'sport') on an empty hash table ht should add the key-value pair to its collection at key 424.
16. Calling ht.add('dear', 'friend') and then ht.add('read', 'book') on the same hash table ht should add both key-value pairs to its collection at index 412 as a nested dictionary.
17. When a key exists in the hash table, the remove() method should remove the given key and its corresponding value from the collection.
18. When the hash table ht contains the 'golf', 'sport' key-value pair, ht.lookup('golf') should return sport.
19. When the 'golf' key does not exist in the hash table ht, ht.lookup('golf') should return None.
20. When the hash table ht contains the 'fcc' key but not the 'cfc' key, ht.lookup('cfc') should return None.
21. When you add ('rose', 'flower') to the hash table, its collection attribute should look like this: { 441: { 'rose': 'flower' }}.
22. When you add a key that hashes to the same value as an existing key, like fcc and cfc, the collection should look like this: { 300: { 'fcc': 'coding', 'cfc':  'chemical' }}.
