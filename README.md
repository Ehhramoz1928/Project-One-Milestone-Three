Project Summary:

The third milestone of the Course Advising Assistance System involved the design and logic for a Binary Search Tree (BST) implementation. The problem addressed in this stage was the need to maintain an inherently sorted collection of courses while still providing efficient O(logn) search and insertion times. By moving to a tree-based architecture, the system gained the ability to print a full, alphabetized course catalog without requiring a separate sorting step, combining organizational efficiency with high-speed performance.

Personal Achievements:

I excelled at designing the recursive logic required for tree traversal and node insertion. My pseudocode clearly outlined how the system would navigate left and right children based on alphanumeric comparisons, ensuring a balanced approach to data storage. I was particularly successful at planning the "In-Order" traversal logic, which allowed the system to meet the project requirement of displaying courses in ascending order with elegant, streamlined code.

Future Enhancements:

To make the tree even more efficient, I could implement self-balancing logic, such as a Red-Black Tree or AVL Tree algorithm, to prevent the structure from becoming a "degenerate" linear list if data is entered in sorted order. Security could be bolstered by implementing access controls within the tree nodes to restrict modification of core curriculum data. Furthermore, adding a threaded binary tree approach could further optimize traversal speeds for extremely large academic databases.

Challenges and Solutions:

The most complex challenge was visualizing and drafting the logic for node deletion and maintaining the tree's integrity when a parent node is removed. I overcame this by breaking the problem into three distinct cases—nodes with zero, one, or two children—and mapping each scenario out logically before finalizing the pseudocode. During this process, I utilized online algorithmic visualizers to confirm my logic, which are tools I have now added to my permanent design toolkit.

Transferable Skills:

This project significantly improved my mastery of recursive thinking and hierarchical data organization. The ability to manage complex relationships between data points through pointers and nodes is a skill that translates directly to working with file systems, XML/JSON parsing, and database indexing. Additionally, the experience of drafting pseudocode for recursive functions is invaluable for communicating complex logic to other team members in a professional environment.

Maintainability and Readability:

I prioritized maintainability by ensuring that the recursive functions were broken down into small, single-purpose blocks of logic. By using standard naming conventions for tree operations—such as Insert, Search, and InOrder—I ensured the code is immediately recognizable to any other developer familiar with standard data structures. The modular design ensures that the tree logic remains independent of the user interface, making the system highly adaptable for future software integrations.

