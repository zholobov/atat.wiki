Data(N)
* load - 1 time - O(N)

Filters
* add - frequently - O(currently found || N)
* remove - frequently - O(N)

Renderer
* render a random page - very frequently - O(1) if in filtered mode index of found exists.
* (un)filter - very frequently - O(1) if in filtered mode index of found exists

Data,Filters -> Something -> Renderer

So question of performance is index that is (re)built in O(N) and accessed in O(1).
* build
* get N matches starting from line X