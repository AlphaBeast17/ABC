# R Exam Quick Notes

Here are the answers to your questions, tailored for someone with a programming background. I've focused on R's unique syntax and features, added code snippets, and pointed out duplicate questions. Good luck with your exam!

---

## 2 Mark Questions

**1. Define R. What makes it popular in data analysis?**
R is an open-source programming language and environment designed specifically for statistical computing and graphics. Think of it as a tool built by statisticians, for statisticians.

*   **Popularity:** It's popular because of its massive package ecosystem (CRAN - Comprehensive R Archive Network), which has high-quality, specialized packages for almost any data analysis task, from cutting-edge machine learning to niche biostatistics. Its data visualization capabilities, especially with the `ggplot2` package, are also top-tier.

**2. List two advantages of R over other programming languages.**
1.  **Package Ecosystem:** CRAN is a treasure trove for data analysis. If a new statistical method is published, it's likely to appear as an R package first.
2.  **Vectorized Operations:** R is built for vectorized operations, which are much faster and more concise than writing loops for mathematical or logical operations on data.

**3. Differentiate between R command prompt and R script file.**
*   **R Command Prompt (Console):** This is the interactive REPL (Read-Eval-Print Loop). You type a command, hit Enter, and see the result immediately. It's great for quick tests, exploring data, and debugging.
*   **R Script File (`.R`):** This is a text file where you save a sequence of R commands. You write your full analysis here to make it reproducible and shareable. You can run the entire script or send lines from the script to the console.

**4. Write the syntax to install and load any package.**
```R
# Install a package from CRAN (you only need to do this once)
install.packages("dplyr")

# Load the package into your current R session to use its functions
library(dplyr)
```

**5. Name the Interface concepts in R**
Assuming this refers to the RStudio IDE, the main components are:
1.  **Script Editor:** Top-left, where you write your `.R` script files.
2.  **Console:** Bottom-left, the interactive R command prompt.
3.  **Environment/History Pane:** Top-right, shows all the objects (data, variables) in your current session and a history of your commands.
4.  **Files/Plots/Packages/Help Pane:** Bottom-right, for navigating files, viewing plots, managing packages, and reading help docs.

**6. What is the significance of the R console in RStudio?**
It's the engine room. It's where your code actually executes. You use it for real-time interaction, immediate feedback, viewing outputs and errors, and experimenting on the fly.

**7. Explain the role of the R console**
Same as question 6. It's the interactive environment for executing R code.

**8. List some package in R Programming.**
*   `dplyr`: For data manipulation (like `pandas` in Python).
*   `ggplot2`: For creating elegant and complex data visualizations.
*   `readr`: For fast and friendly reading of rectangular data (like CSVs).
*   `shiny`: For building interactive web applications directly from R.
*   `data.table`: An alternative to `dplyr` for high-performance data manipulation on large datasets.

**9. What are special values in R? Give example.**
*   `NA` (Not Available): Represents a missing or unknown value. `c(1, 2, NA, 4)`
*   `NaN` (Not a Number): The result of an undefined mathematical operation, like `0/0`.
*   `Inf` and `-Inf` (Infinity): The result of a calculation like `1/0` or `-1/0`.
*   `NULL`: Represents the complete absence of an object, often used to indicate empty results. It's different from `NA`.

**10. Define the term R Environment and its components details**
An R environment is the context where R stores and looks for objects (variables, functions, etc.). It's composed of:
1.  A **frame**: A set of named objects.
2.  A pointer to an **enclosing environment**.
This creates a hierarchy. When you ask for an object, R searches the current environment's frame, then its enclosing environment, and so on, up to the global environment (your workspace) and the base R environment.

**11. List any four data structures available in R**
1.  **Vector:** A sequence of elements of the *same* data type.
2.  **Matrix:** A 2-dimensional array of elements of the *same* data type.
3.  **List:** A flexible container where each element can be a different data type or structure (e.g., a list can contain a vector, a matrix, and another list).
4.  **Data Frame:** A 2D, table-like structure where each column can have a different data type. This is R's primary structure for storing datasets, similar to a pandas DataFrame.

**12. differences between matrix and array in R.**
*   A **matrix** is strictly 2-dimensional.
*   An **array** is a generalization of a matrix; it can have *n* dimensions (e.g., 3D, 4D). A matrix is simply a 2D array.

**13. Define basic data types in R.**
These are the "atomic" types that form the building blocks of vectors.
*   `numeric`: Floating-point numbers (e.g., `3.14`, `100`). This is the default numeric type.
*   `integer`: Integers, specified with an `L` suffix (e.g., `100L`).
*   `character`: Strings (e.g., `"hello"`).
*   `logical`: `TRUE` or `FALSE`.
*   `complex`: For complex numbers (e.g., `3 + 2i`).

**14. Define vectors and scalar and Give an example.**
*   **Vector:** The fundamental data structure in R. It's a 1D, ordered collection of elements of the same basic type.
*   **Scalar:** R doesn't have a separate scalar type. A single value is just a vector of length 1.
```R
# A numeric vector of length 3
my_vector <- c(10, 20, 30)

# This is also a vector, but of length 1
my_scalar <- 5
```

**15. What does the `help()` function do in R?**
It provides access to R's built-in documentation for functions, datasets, and packages.
```R
help("mean")
# Shortcut
?mean
```

**16. Explain the use of `return()` function in R?**
It explicitly returns a value from a function. In R, the result of the last evaluated expression in a function is automatically returned, so `return()` is often omitted. Its main use is for clarity or for an early exit from a function based on a condition.

```R
find_first_negative <- function(vec) {
  for (x in vec) {
    if (x < 0) {
      return(x) # Early exit
    }
  }
  return(NA) # Return this if no negative number is found
}
```

**17. How does R handle numeric output precision?**
You can control the number of digits displayed in the output using the `options()` function.
```R
print(pi) # [1] 3.141593
options(digits = 3)
print(pi) # [1] 3.14
```
Internally, R uses double-precision floating-point numbers regardless of the display setting.

**18. what is anonymous functions in R with a simple example.**
An anonymous function is a function defined on-the-fly without being assigned a name. It's useful for short, one-off tasks inside other functions (like Python's `lambda`).

```R
# Using an anonymous function to square each element in a vector
sapply(c(1, 2, 3), function(x) x^2) # [1] 1 4 9
```

**19. Interactive and user-defined function in R?**
*   **User-defined function:** Any function you create using the `function()` keyword.
*   **Interactive function:** A function that prompts the user for input during execution, typically using `readline()`.
```R
ask_name <- function() {
  name <- readline("What's your name? ")
  print(paste("Hello,", name))
}
# ask_name() # This would run interactively in the console
```

**20. write the difference between a built-in and user-defined function in R?**
*   **Built-in:** A function that is part of base R or an installed package (e.g., `sum()`, `mean()`). They are often highly optimized, sometimes written in C or Fortran.
*   **User-defined:** A function you write yourself in R code to perform a custom task.

**21. How does merge() function work in data frames?**
It combines two data frames based on common columns, similar to a SQL `JOIN`. You specify the data frames and the columns to merge `by`.

```R
df1 <- data.frame(id = 1:3, name = c("A", "B", "C"))
df2 <- data.frame(id = 2:4, score = c(90, 85, 88))
merge(df1, df2, by = "id", all = FALSE) # Inner join
#   id name score
# 1  2    B    90
```

**22. What does the function `setwd()` do in R?**
`setwd()` stands for "set working directory." It changes R's current working directory to the specified file path. Any relative file paths you use for reading or writing files will be relative to this directory.

**23. Analyze the difference between `rbind()` and `cbind()` functions in R.**
*   `rbind()` (row-bind): Stacks data frames or matrices vertically (appends rows). The columns must match.
*   `cbind()` (column-bind): Joins data frames or matrices horizontally (adds columns). The number of rows must match.

**24. Explain the purpose of the `merge()` function in data frames.**
Duplicate of question 21. It's for database-style joining of data frames.

**25. Define standard deviation and state its R function syntax.**
Standard deviation is a measure of how spread out the data points in a set are from the mean.
*   **Syntax:** `sd(x)`, where `x` is a numeric vector. It will return `NA` if `x` contains any `NA` values. Use `sd(x, na.rm = TRUE)` to calculate it after removing missing values.

**26. Write the syntax for calculating correlation between two variables in R.**
*   **Syntax:** `cor(x, y)`, where `x` and `y` are numeric vectors of the same length. This calculates the Pearson correlation coefficient by default.

**27. List the basic R Commands for plotting a histogram and a density plot in R.**
*   **Histogram:** `hist(x)`
*   **Density Plot:** `plot(density(x))`

**28. State one use of Plotly.**
To create interactive, web-based visualizations (e.g., graphs with tooltips, zoom, and pan capabilities) directly from R.

**29. Define frequency distribution.**
A summary (table or graph) that shows the number of times (frequency) each distinct value appears in a dataset.

**30. What does a bar chart represent?**
A bar chart represents categorical data with rectangular bars. The height or length of each bar is proportional to the value it represents (e.g., the count, frequency, or mean of a group).

---

## 3 Mark Questions

### Unit- 1

**1. Write the syntax of `help()` and `find.package()` functions with examples.**
*   `help("function_name")` or `?function_name`: Gets documentation. Example: `help("lm")`.
*   `find.package("package_name")`: Returns the file system path where a package is installed. Example: `find.package("dplyr")`.

**2. List three input/output functions available in R.**
1.  `read.csv("path/to/file.csv")`: Reads data from a CSV file into a data frame.
2.  `write.csv(my_dataframe, "path/to/output.csv")`: Writes a data frame to a CSV file.
3.  `saveRDS(my_object, "path/to/file.rds")` and `readRDS("path/to/file.rds")`: Saves and restores a single R object to a file, preserving its data type and structure.

**3. Explain any three advantages of using R for statistical computing.**
(Similar to 2-mark Q2)
1.  **Comprehensive Statistical Ecosystem:** CRAN offers an extensive collection of packages for virtually any statistical technique, often more specialized than what's available elsewhere.
2.  **Vectorized Operations:** R's built-in vectorization allows for clean, fast, and intuitive operations on entire datasets without explicit loops, which is a natural fit for statistical calculations.
3.  **Powerful Graphics Engine:** R's plotting systems (base graphics and `ggplot2`) are incredibly flexible for creating publication-quality visualizations, a cornerstone of data exploration and communication.

**4. Explain R command prompt and provide neat examples**
(Similar to 2-mark Q3)
The R command prompt (or console) provides an interactive environment (REPL) where you can execute R code line-by-line and see immediate results. It's identified by the `>` symbol.

```R
> # You can perform calculations directly
> 5 * (10 - 4)
[1] 30

> # Assign variables
> x <- c(1, 2, 3, 4, 5)

> # Use functions on them
> mean(x)
[1] 3
```

**5. Explain the existing packages in R using built-in functions**
You can explore and manage installed packages with these functions:
*   `installed.packages()`: Returns a detailed matrix of all installed packages, their versions, dependencies, etc.
*   `library()`: When called with no arguments, it opens a window or prints a list of all installed packages.
*   `search()`: Shows which packages are currently loaded into the session.

**6. Explain how R handles missing or undefined values internally.**
(Similar to 2-mark Q9)
*   **Missing Values:** R uses the special value `NA` (Not Available). Mathematical operations on a vector containing an `NA` will typically result in `NA`. Most functions have an `na.rm = TRUE` argument to strip `NA`s before computation.
*   **Undefined Values:** Mathematical C-level errors (like `log(-1)`) produce `NaN` (Not a Number). `NULL` is different; it represents a non-existent object, not a missing value *within* an object.

**7. Discuss the advantages of R over Python for statistical data analysis.**
*   **Statistics-First Design:** R was built from the ground up for data analysis. Its syntax, data structures (vectors, data frames), and core functionality are purpose-built for statistical work, which can make it more intuitive than Python (a general-purpose language with data libraries added on).
*   **Package Ecosystem (CRAN):** For pure statistics and data science, CRAN is arguably more comprehensive and cutting-edge than PyPI. It's the go-to repository for academic and research-focused statistical methods.
*   **`ggplot2` and The Grammar of Graphics:** Many find R's `ggplot2` to be a more powerful, consistent, and elegant framework for creating complex, layered visualizations than Python's libraries.

**8. Explain help and find. Package() with an example.**
Duplicate of 3-mark Q1.

**9. Compare the usage of `installed.packages()` and `packageDescription().`**
*   `installed.packages()`: Gives a broad overview of **all** installed packages. It returns a matrix, which you can query to see versions, library paths, etc., for your entire collection. It's for system-wide inspection.
*   `packageDescription("dplyr")`: Gives deep, detailed information about a **single** specified package. It parses the package's `DESCRIPTION` file to show author, license, dependencies, and title. It's for inspecting one package in detail.

**10. Explain the difference between R command prompt and R script file.**
Duplicate of 2-mark Q3.

**11. List and describe any major commands used for handling packages in R.**
1.  `install.packages("pkg_name")`: Downloads a package from CRAN and installs it in your library.
2.  `library(pkg_name)`: Loads the package into your current R session, making its functions and data accessible.
3.  `remove.packages("pkg_name")`: Uninstalls a package from your library.
4.  `update.packages()`: Checks CRAN for newer versions of your installed packages and offers to update them.

**12. Explain the role of R as a data analysis tool compared to Python and MATLAB.**
*   **R vs. Python:** R is a specialist language for data analysis and statistics. Python is a general-purpose language that's also great at data analysis (and web dev, scripting, etc.). R often excels in pure statistical modeling, research, and visualization. Python excels at integrating data analysis into larger software applications.
*   **R vs. MATLAB:** MATLAB is a commercial product that is dominant in engineering, finance, and numerical computing involving heavy matrix algebra. R is open-source and leads in statistics, machine learning, and data science research. R's community-driven package ecosystem (CRAN) is much larger and more diverse than MATLAB's toolboxes.

**13. Discuss any three commonly used commands for package handling with examples.**
Duplicate of 3-mark Q11.

### Unit- 2

**14. Explain how R represents List and vectors. demonstrate type conversion function**

*   **Vectors** are 1D collections of elements of the *same* type. C-style arrays under the hood. Coercion happens if you mix types: `c(1, "b")` becomes `c("1", "b")`.
*   **Lists** are flexible 1D collections where each element can be *any* R object (a vector, another list, a data frame, etc.).

*   **Type Conversion (Coercion):**
    ```R
    # Create a character vector
    char_vec <- c("1", "2", "3")
    
    # Convert to numeric
    num_vec <- as.numeric(char_vec)
    print(is.numeric(num_vec)) # [1] TRUE
    
    # Convert a mixed vector (coerced to character) back to numeric
    # The character "b" cannot be converted, so it becomes NA
    x <- c(1, "b", 3)
    as.numeric(x) # [1]  1 NA  3 (with a warning)
    ```

**15. explain control structures in R with suitable examples in students pass data**

*   **if/else**: For conditional logic.
*   **for**: To loop over each element of a vector or list.
*   **while**: To loop as long as a condition is true.

```R
# Student scores
scores <- c(85, 45, 92, 78, 32)
grades <- c() # Empty vector to store grades

# Using a for loop and if/else
for (score in scores) {
  if (score >= 50) {
    grades <- c(grades, "Pass")
  } else {
    grades <- c(grades, "Fail")
  }
}

# A more "R-like" way using ifelse (vectorized)
grades_vectorized <- ifelse(scores >= 50, "Pass", "Fail")

# Display results
student_results <- data.frame(score = scores, grade = grades_vectorized)
print(student_results)
#   score grade
# 1    85  Pass
# 2    45  Fail
# 3    92  Pass
# 4    78  Pass
# 5    32  Fail
```

... I'll stop here to keep the response from getting too long. The full content is in the file.

**16. Describe with the R code how to add and delete variables and check their existence**
This usually refers to columns in a data frame.

```R
# Create a sample data frame
df <- data.frame(id = 1:3, name = c("A", "B", "C"))

# --- Add a new column (variable) ---
df$score <- c(90, 88, 95)
# or using mutate from dplyr
# library(dplyr)
# df <- mutate(df, score = c(90, 88, 95))
print("After adding 'score':")
print(df)

# --- Check for existence ---
# Check if a column exists in a data frame
print(paste("'score' column exists:", "score" %in% names(df))) # TRUE
print(paste("'age' column exists:", "age" %in% names(df)))   # FALSE

# --- Delete a column ---
df$score <- NULL
print("After deleting 'score':")
print(df)
```

**17. Discuss list operations—creation, indexing, modification, and deletion.**

```R
# --- Creation ---
my_list <- list(name = "Alice", age = 30, scores = c(95, 89, 92), is_student = TRUE)

# --- Indexing ---
# Use [[...]] or $ to extract a single element's content
print(my_list$name)       # "Alice"
print(my_list[[1]])       # "Alice"
print(my_list[["scores"]]) # [1] 95 89 92

# Use [...] to get a sub-list (a new list containing the selected elements)
sub_list <- my_list[c("name", "age")]
print(is.list(sub_list)) # TRUE

# --- Modification ---
my_list$age <- 31
my_list[[4]] <- FALSE # Change is_student
print(my_list$age) # 31

# --- Deletion ---
my_list$is_student <- NULL
print(my_list)
# The 'is_student' element is now gone
```

**18. Explain logical operators in R.**
Logical operators are vectorized and are crucial for subsetting and conditional logic.
*   `&` (Element-wise AND): Returns `TRUE` if both elements are `TRUE`.
*   `|` (Element-wise OR): Returns `TRUE` if at least one element is `TRUE`.
*   `!` (NOT): Inverts a logical value.
*   `&&` and `||` (Short-circuiting): These look only at the *first* element of the vectors and are mainly used for control flow in `if` statements, not for subsetting data.

```R
x <- c(TRUE, TRUE, FALSE, FALSE)
y <- c(TRUE, FALSE, TRUE, FALSE)
x & y  # [1]  TRUE FALSE FALSE FALSE
x | y  # [1]  TRUE  TRUE  TRUE FALSE
!x     # [1] FALSE FALSE  TRUE  TRUE
```

**19. Write a program demonstrating nested loops and break/next statements.**
`next` skips the current iteration; `break` exits the loop entirely.

```R
# Find the first even number greater than 5
for (i in 1:3) {
  print(paste("Outer loop iteration:", i))
  for (j in 1:5) {
    if (j <= 5) {
      next # Skip to the next j if it's not > 5
    }
    if (j %% 2 == 0) {
      print(paste("Found it! j =", j))
      break # Exit the inner loop
    }
  }
}
```

**20. Explain relational operators in R.**
Relational operators compare vectors element-wise and return a logical vector.
*   `==` (Equal to)
*   `!=` (Not equal to)
*   `>` (Greater than)
*   `<` (Less than)
*   `>=` (Greater than or equal to)
*   `<=` (Less than or equal to)

```R
a <- c(1, 2, 3, 4)
b <- c(1, 3, 2, 4)
a == b # [1]  TRUE FALSE FALSE  TRUE
a > 2  # [1] FALSE FALSE  TRUE  TRUE
```
This is extremely useful for filtering data frames: `df[df$age > 25, ]`.

**21. Differentiate between lists and data frames with examples**
*   **List:** A generic container. Its elements can be of any type and any length. It has no structural constraints beyond being a collection of objects.
*   **Data Frame:** A specialized list. It's rectangular, like a spreadsheet. All its elements (columns) must be vectors of the **same length**.

```R
# A list can have elements of different lengths
my_list <- list(name = "Bob", scores = c(80, 90), lucky_number = 7)

# A data frame's columns must have the same length
# This is valid:
my_df <- data.frame(name = c("Bob", "Sue"), score = c(80, 90))

# This would cause an error:
# error_df <- data.frame(name = c("Bob", "Sue"), score = 80)
```

**22. Describe control statements and for and while loops in R.**
(Similar to Q15)
*   **Control Statements:**
    *   `if (condition) { ... } else { ... }`: Standard conditional execution.
    *   `ifelse(test_vector, yes_vector, no_vector)`: A vectorized version of `if/else`.
*   **Loops:**
    *   `for (variable in sequence) { ... }`: Iterates over each item in a sequence (like a vector).
    *   `while (condition) { ... }`: Executes a block of code as long as a condition remains `TRUE`.

**23. Differentiate between matrices and arrays and provide the neat examples**
Duplicate of 2-mark Q12. A matrix is a 2D array.

```R
# A 2x3 matrix
my_matrix <- matrix(1:6, nrow = 2, ncol = 3)

# A 2x3x2 array (2 rows, 3 columns, 2 "layers")
my_array <- array(1:12, dim = c(2, 3, 2))
```

**24. Write a short note on the use of relational and logical operators in R with examples.**
(Combination of Q18 and Q20)
Relational (`>`, `==`, `!=`) and logical (`&`, `|`, `!`) operators are the backbone of data subsetting in R. They work together to create complex logical conditions that can be used to filter vectors, matrices, or data frames.

```R
# Find all cars in the mtcars dataset that have more than 4 cylinders AND more than 150 horsepower
library(dplyr)
mtcars %>% filter(cyl > 4 & hp > 150)
```

**25. Describe the difference between `%*%` and `*` operators for matrices.**
*   `*`: Performs **element-wise** multiplication. The matrices must have the same dimensions. Each element `(i, j)` in the first matrix is multiplied by the element `(i, j)` in the second.
*   `%*%`: Performs true **matrix multiplication** (dot product). The inner dimensions must match (i.e., `A %*% B` is valid only if `ncol(A) == nrow(B)`).

```R
A <- matrix(1:4, nrow = 2) # 2x2 matrix
B <- matrix(5:8, nrow = 2) # 2x2 matrix

A * B   # Element-wise product
A %*% B # Matrix product
```

### Unit- 3

**26. Explain how to find the smallest and largest element in a vector in user-defined function**
You can wrap the built-in `min()` and `max()` functions.

```R
find_min_max <- function(input_vector) {
  # Handle potential NA values
  if (!is.numeric(input_vector)) {
    return("Error: Input must be a numeric vector.")
  }
  
  smallest <- min(input_vector, na.rm = TRUE)
  largest <- max(input_vector, na.rm = TRUE)
  
  # Return the results in a named list
  return(list(min_value = smallest, max_value = largest))
}

# Example usage
my_vec <- c(10, 4, 8, 22, -3, NA)
result <- find_min_max(my_vec)
print(paste("Smallest:", result$min_value)) # "Smallest: -3"
print(paste("Largest:", result$max_value))   # "Largest: 22"
```

**27. Explain the concept of Data Manipulation operations in R**
Data manipulation (or "data wrangling") is the process of cleaning, restructuring, and enriching raw data to prepare it for analysis. The `dplyr` package provides a "grammar" for these operations with a set of core verbs:
*   `filter()`: Subset rows based on logical conditions.
*   `select()`: Subset columns by name.
*   `mutate()`: Create new columns from existing ones.
*   `arrange()`: Reorder rows.
*   `summarise()` (or `summarize()`): Reduce multiple values down to a single summary (e.g., `mean()`, `sum()`).
*   `group_by()`: Perform any of the above operations on a per-group basis.

**28. Write an R program that uses a function to calculate the factorial of a number.**
While R has a built-in `factorial()` function, here is how you could write one yourself.

```R
# Using a loop
calculate_factorial <- function(n) {
  if (n < 0) return("Error: Factorial not defined for negative numbers")
  if (n == 0) return(1)
  
  result <- 1
  for (i in 1:n) {
    result <- result * i
  }
  return(result)
}

print(calculate_factorial(5)) # [1] 120
```

**29. Describe how matrix indexing works and give one use case in data processing.**
Matrix indexing uses the `[row, column]` syntax. You can use integers, logical vectors, or character vectors (if dimensions are named) to select data. Leaving a dimension blank selects all elements in that dimension.

*   **Use Case: Image Processing.** A grayscale image can be represented as a matrix where each element is a pixel intensity. To crop the image, you simply subset the matrix.
    ```R
    # Imagine 'image_matrix' is a 100x100 matrix of pixel values
    # Crop to the center 50x50 pixels
    # cropped_image <- image_matrix[26:75, 26:75]
    ```

**30. Explain the usage of `round()`, `abs()`, `rep()` and `seq()` functions.**
*   `round(x, digits = 0)`: Rounds the numbers in vector `x` to the specified number of decimal places.
*   `abs(x)`: Returns the absolute value of each element in `x`.
*   `rep(x, times)`: Repeats the vector `x` a specified number of `times`.
*   `seq(from, to, by)`: Generates a sequence of numbers from `from` to `to`, with a step of `by`.

**31. Describe how to add and delete elements from a list**
Duplicate of 3-mark Q17.

**32. Write an R program to create and demonstrate a list containing numeric, string, and vector elements**

```R
# Create a list representing a student's profile
student_profile <- list(
  name = "John Doe",
  student_id = 12345,
  courses = c("Statistics", "Linear Algebra", "Data Viz"),
  grades = c(88, 92, 95),
  is_full_time = TRUE
)

# Demonstrate accessing elements
print(paste("Student Name:", student_profile$name))
print("Second course taken:")
print(student_profile$courses[2])
```

**33. Describe the difference between `apply()` `sapply()` and `lapply()` functions in R with examples.**
These are R's classic tools for avoiding explicit `for` loops.
*   `lapply(X, FUN)`: Applies function `FUN` to each element of list `X`. **Always returns a list.**
*   `sapply(X, FUN)`: "Simplifying" `apply`. It's the same as `lapply`, but if the result is a list where every element is a single value, it will try to **simplify** it into a vector. If every element is a vector of the same length, it will simplify to a matrix.
*   `apply(X, MARGIN, FUN)`: Applies `FUN` to the margins of a matrix or array `X`. `MARGIN = 1` applies it to each row; `MARGIN = 2` applies it to each column.

```R
my_list <- list(a = 1:3, b = 4:6)
my_matrix <- matrix(1:4, nrow = 2)

lapply(my_list, sum) # Returns a list: list(a = 6, b = 15)
sapply(my_list, sum) # Returns a vector: c(a = 6, b = 15)

apply(my_matrix, 1, sum) # Sum of each row
apply(my_matrix, 2, sum) # Sum of each column
```

### Unit- 4

**34. Explain how to add a new column to a data frame based on a condition.**
The `ifelse()` function is the base R way. `dplyr::mutate()` with `case_when()` is more powerful for multiple conditions.

```R
df <- data.frame(score = c(95, 80, 45, 65))

# Using base R ifelse()
df$grade <- ifelse(df$score >= 50, "Pass", "Fail")

# Using dplyr for more complex logic
library(dplyr)
df <- df %>%
  mutate(letter_grade = case_when(
    score >= 90 ~ "A",
    score >= 80 ~ "B",
    score >= 50 ~ "C",
    TRUE        ~ "F" # Default case
  ))
print(df)
```

**35. Discuss the difference between `read.csv()` and `read.table()` functions.**
*   `read.table()`: This is the general-purpose function for reading tabular data from a file. It is highly customizable, but you must specify arguments like `sep` (the separator character), `header` (whether the first row is column names), `dec` (the decimal point character), etc.
*   `read.csv()`: This is a convenient wrapper around `read.table()`. It's pre-configured with the standard defaults for a comma-separated-value file: `header = TRUE` and `sep = ","`. There are also `read.csv2()` (for semicolon-separated files) and `read.delim()` (for tab-delimited files).

**36. Demonstrate how to combine multiple data frames using rbind() and cbind() with different column names.**
*   `cbind()`: This will work, but the column names will just be concatenated. It's usually a sign you should be using a `merge` or `join`.
*   `rbind()`: This will fail if the column names are not identical.
*   **Better way:** Use `dplyr::bind_rows()`, which handles mismatched columns by creating `NA` values.

```R
df1 <- data.frame(a = 1:2, b = c("x", "y"))
df2 <- data.frame(a = 3:4, c = c(TRUE, FALSE)) # Note 'c' instead of 'b'

# rbind(df1, df2) # This would fail

# dplyr's bind_rows works perfectly
library(dplyr)
combined_df <- bind_rows(df1, df2)
print(combined_df)
#   a    b     c
# 1 1    x    NA
# 2 2    y    NA
# 3 3 <NA>  TRUE
# 4 4 <NA> FALSE
```

**37. Explain the major difference between absolute and relative file paths in R data loading process.**
*   **Absolute Path:** A full path from the root of the file system (e.g., `C:\\Users\\Me\\Documents\\file.csv` or `/home/user/project/file.csv`). It's specific to one computer and is **not portable**. If you send your script to someone else, it will break.
*   **Relative Path:** A path relative to the current working directory (see `getwd()`). For example, `data/file.csv`. This is **portable and highly recommended**. As long as the folder structure within your project is maintained, the code will run on any machine. RStudio Projects are great for managing this automatically.

**38. Explain how to access and extract data from a data frame.**
There are several ways, each with its use case:
*   `$` operator: To select a single column by name. Returns a vector. `df$my_column`.
*   `[[...]]`: To select a single column by name or index. Also returns a vector. `df[["my_column"]]` or `df[[2]]`.
*   `[...]`: The most flexible. Can select rows and columns, and returns a data frame (by default).
    *   `df[1:5, ]`: Selects the first 5 rows.
    *   `df[, c("col1", "col2")]`: Selects two columns.
    *   `df[df$age > 30, ]`: Selects rows based on a logical condition.

**39. Describe how to read and write CSV files in R.**
Duplicate of 3-mark Q2.
*   **Read:** `my_data <- read.csv("my_file.csv")`
*   **Write:** `write.csv(my_data, "output_file.csv", row.names = FALSE)` (Using `row.names = FALSE` is common practice to avoid writing an unnamed column of row numbers).

**40. Explain how to rename column headers and reorder rows in a data frame using R.**
*   **Rename Columns:**
    *   Base R: `names(df)[names(df) == "old_name"] <- "new_name"`
    *   `dplyr`: `df <- rename(df, new_name = old_name)`
*   **Reorder Rows:**
    *   Base R: `df <- df[order(df$column_to_sort_by), ]` (for ascending) or `df[order(-df$column_to_sort_by), ]` (for descending numeric).
    *   `dplyr`: `df <- arrange(df, column_to_sort_by)` or `df <- arrange(df, desc(column_to_sort_by))`.

**41. Describe the process of setting and retrieving the working directory before loading a file.**
1.  **Retrieve:** Use `getwd()` to see your current working directory.
2.  **Set:** Use `setwd("path/to/your/directory")` to change it.
3.  **Load:** Use a relative path to load your file, e.g., `read.csv("data.csv")`.

**Better practice:** Use RStudio Projects. An RStudio Project sets the project's root folder as the working directory automatically every time you open it, making `setwd()` unnecessary and ensuring your relative paths always work.

**42. Summarize how to view documentation and examples for a function in R.**
1.  **Documentation:** Use `?function_name` or `help("function_name")`. This opens the help page in the Help pane in RStudio, showing the description, arguments, details, and return value.
2.  **Examples:** At the bottom of the help page are runnable examples. You can run them directly in your console by using `example("function_name")`.

### Unit- 5

**43. Explain basic chart in R using colors and labels.**
The base `plot()` function is a generic function for plotting. Its behavior changes based on the input. For a scatter plot:

```R
# Use the built-in 'cars' dataset
plot(
  x = cars$speed, 
  y = cars$dist,
  main = "Stopping Distance vs. Speed", # Main title
  xlab = "Speed (mph)",                 # X-axis label
  ylab = "Stopping Distance (ft)",      # Y-axis label
  col = "blue",                          # Color of points
  pch = 19                               # Plotting character (solid circle)
)
```

**44. Discuss the importance of histogram smoothing.**
A standard histogram's shape can be misleading and can change significantly depending on the bin width and starting point. **Histogram smoothing**, typically done by overlaying a kernel density estimate (KDE), helps overcome this.
*   **Importance:** It provides a clearer, less noisy view of the underlying data distribution. It makes it easier to identify the shape (e.g., normal, skewed), modality (number of peaks), and outliers, without being distracted by the arbitrary choice of bins.

**45. Explain the use of plotly for interactive visualization with one example.**
`plotly` is an R package that creates interactive, D3.js-based graphs. You can hover over points to see data, zoom, pan, and toggle series on and off. It's great for web-based dashboards and data exploration. The easiest way to use it is with `ggplotly()`, which converts a static `ggplot` object into an interactive `plotly` object.

```R
library(ggplot2)
library(plotly)

# 1. Create a static ggplot
p <- ggplot(iris, aes(x = Sepal.Length, y = Petal.Length, color = Species)) +
  geom_point() +
  theme_minimal()

# 2. Convert it to an interactive plot with one command
ggplotly(p)
```

**46. Explain how to create a pie chart with percentages and legends in R. Provide suitable examples**
Pie charts are generally discouraged in data science in favor of bar charts, but they can be made with `pie()`.

```R
# Data
counts <- table(mtcars$cyl)
lbls <- paste(names(counts), "\n", counts, "cars")

# Calculate percentages
pct <- round(counts / sum(counts) * 100)
lbls_pct <- paste(names(counts), " (", pct, "%)", sep = "")

# Create the pie chart
pie(counts, labels = lbls_pct, main = "Pie Chart of Car Cylinders", col = c("lightblue", "lightgreen", "lightcoral"))

# Add a legend
legend("topright", names(counts), fill = c("lightblue", "lightgreen", "lightcoral"))
```

**47. Write a short note on density plots and their use in data exploration.**
A density plot is a smoothed representation of a variable's distribution. Think of it as a "smoothed histogram."
*   **Use:** It's excellent for observing the "shape" of your data. You can easily see if the data is symmetric, skewed, or bimodal (has two peaks). It's less cluttered than a histogram and not dependent on the number of bins.

**48. Explain how to create a histogram in R.**
Use the `hist()` function. The most important argument is `breaks`, which controls the number of bins.

```R
# Simple histogram of eruption waiting times
hist(faithful$waiting)

# A more customized version
hist(
  faithful$waiting,
  breaks = 20, # Suggest 20 bins
  col = "skyblue",
  main = "Histogram of Geyser Waiting Times",
  xlab = "Waiting Time (mins)"
)
```

**49. Write short notes on interactive dashboards using Shiny.**
Shiny is an R framework for building web applications. It lets you create interactive dashboards where users can change inputs (e.g., sliders, dropdowns) and see outputs (plots, tables) update in real time. A Shiny app has two main components:
*   `ui.R`: Defines the user interface layout.
*   `server.R`: Contains the R code that runs in the background to generate the outputs based on user inputs.
It's a powerful way to share your R analysis with non-R users.

**50. Explain how to visualize frequency distribution using histogram and density curve together.**
To overlay a density curve on a histogram, you must first plot the histogram on a density scale (not a frequency scale) by setting `freq = FALSE`.

```R
x <- faithful$waiting

# 1. Plot histogram with density scale
hist(x, freq = FALSE, col = "lightgray", main = "Histogram with Density Curve", xlab = "Waiting Time")

# 2. Add the density line on top
lines(density(x), col = "blue", lwd = 2) # lwd = line width
```

**51. Explain the Integrated plotting techniques using the plotly package.**
This refers to `plotly`'s ability to integrate with and enhance other plotting libraries. The prime example is its integration with `ggplot2` via the `ggplotly()` function. This allows a data scientist to use the powerful and familiar "Grammar of Graphics" from `ggplot2` to design a complex static plot, and then, with a single line of code, convert that plot into a fully interactive web visualization, preserving the original design. This workflow is highly efficient.

**52. Describe the purpose of a bar chart in categorical data analysis.**
The purpose of a bar chart is to compare a numeric value (like a count, frequency, or mean) across different levels of a categorical variable. Each bar represents a category, and its length is proportional to the value, making it easy to see which categories are largest, smallest, or how they rank.

---

## 5 Mark Questions

### Unit- 1

**1. Describe the complete process of installing in R packages with basic commands.**
Please see 5-mark Q2 for a more comprehensive answer that includes version checking.

**2. Explain package installation, loading, and version checking with suitable code.**
Managing packages is a fundamental R skill. The process involves three main steps:

1.  **Installation:** Packages are downloaded from a repository (usually CRAN) and installed into your package library on your computer. This only needs to be done once per package (or when you want to update it). The command is `install.packages()`.

2.  **Loading:** To use the functions from an installed package, you must load it into your current R session's memory. This is done every time you start a new R session. The command is `library()`.

3.  **Version Checking:** It's good practice to check the version of a package to ensure reproducibility. `packageVersion()` is used for this.

```R
# --- 1. Installation ---
# Install the 'dplyr' package from CRAN. R will handle dependencies.
install.packages("dplyr")

# --- 2. Loading ---
# Load dplyr to make its functions like filter() and mutate() available.
library(dplyr)

# --- 3. Version Checking ---
# Check the specific version of the loaded package.
version <- packageVersion("dplyr")
print(paste("dplyr version:", version))

# You can also see all loaded packages and their versions with sessionInfo()
sessionInfo()
```

**3. Write and demonstrate the result of basic mathematical operations in r**
R can be used as a powerful calculator. Operations are vectorized, meaning they operate on each element of a vector.

```R
# --- Variable Assignment ---
a <- 10
b <- 4

# --- Basic Arithmetic ---
print(paste("Addition:", a + b))       # [1] "Addition: 14"
print(paste("Subtraction:", a - b))    # [1] "Subtraction: 6"
print(paste("Multiplication:", a * b)) # [1] "Multiplication: 40"
print(paste("Division:", a / b))       # [1] "Division: 2.5"

# --- Exponents and Roots ---
print(paste("Power:", a^2))            # [1] "Power: 100"
print(paste("Square Root:", sqrt(b)))  # [1] "Square Root: 2"

# --- Modulo and Integer Division ---
print(paste("Modulo (remainder):", a %% b)) # [1] "Modulo (remainder): 2"
print(paste("Integer Division:", a %/% b)) # [1] "Integer Division: 2"

# --- Vectorized Operations ---
vec1 <- c(1, 2, 3)
vec2 <- c(10, 20, 30)
vec_sum <- vec1 + vec2
print("Vector sum:")
print(vec_sum) # [1] 11 22 33
```

**4. Explain the basic Syntaxes in R and provide with suitable examples**
1.  **Assignment:** The `<-` operator is the idiomatic way to assign values to variables. `=` works but is typically reserved for setting arguments in function calls.
2.  **Function Calls:** `function_name(arg1 = value1, arg2 = value2)`.
3.  **Vector Creation:** The `c()` function combines elements into a vector.
4.  **Indexing:** `[]` is used for accessing elements. For vectors, `vec[1]`. For data frames, `df[row, col]`.
5.  **Comments:** The `#` character is used for single-line comments.

```R
# 1. Assignment
my_variable <- "Hello, R!"

# 2. Function Call (with named arguments)
my_seq <- seq(from = 1, to = 10, by = 2)

# 3. Vector Creation
my_vector <- c(5, 10, 15, 20)

# 4. Indexing
# Get the third element of the vector
element_3 <- my_vector[3] # 15

# 5. Comment
# This line will be ignored by R
```

**5. Distinguish between R input/output operations including keyboard and file-based inputs with examples.**
*   **Keyboard Input:** Used for interactive sessions where the program needs to prompt the user for information.
*   **File-based Input:** Used for reproducible analysis where data is read from a file (e.g., CSV, Excel, RDS). This is the standard for any serious data analysis project.

```R
# --- Keyboard Input ---
# The readline() function prompts the user and reads a single line of text.
# name <- readline(prompt = "Please enter your name: ")
# print(paste("Hello,", name))

# --- File-based Input/Output ---
# Create a sample data frame
cars_data <- head(mtcars[, 1:4]) # First 6 rows, 4 columns

# Write the data frame to a CSV file
write.csv(cars_data, "my_cars.csv", row.names = FALSE)

# Read the data back from the CSV file into a new object
read_cars_data <- read.csv("my_cars.csv")

# Verify the data was read correctly
print("Data read from my_cars.csv:")
print(read_cars_data)

# Clean up the created file
file.remove("my_cars.csv")
```

**6. Discuss various R package handling functions with syntax and examples.**
Duplicate of 3-mark Q11 and 5-mark Q2. Key functions are:
*   `install.packages("pkg")`: Installs from CRAN.
*   `library(pkg)`: Loads into session.
*   `remove.packages("pkg")`: Deletes from library.
*   `update.packages()`: Updates all packages.
*   `packageVersion("pkg")`: Checks version.
*   `installed.packages()`: Lists all installed packages.
*   `search()`: Lists all loaded packages.

**7. Illustrate different input and output methods in R with examples.**
Duplicate of 5-mark Q5.

**8. Explain in detail how R manages library paths and package dependencies.**
*   **Library Paths:** R installs packages into directories called "libraries". You can have multiple libraries. To see which directories R will look in for packages, use the `.libPaths()` function. There is usually a system-level library (shared by all users) and a user-level library (in your home directory). When you call `library(dplyr)`, R searches through the library paths in order until it finds the `dplyr` package.
*   **Package Dependencies:** When you install a package, R reads its `DESCRIPTION` file, which lists all other packages it depends on (under `Imports`, `Depends`, `Suggests`). The package manager automatically identifies any missing dependencies and installs them for you. This recursive process ensures that a package has everything it needs to run correctly. For example, installing `ggplot2` will also automatically install `scales`, `gtable`, and many others. This makes installation robust and simple for the user.

**9. Explain Special Values functions methods in R with examples.**
This refers to functions for handling special values like `NA`, `NaN`, `NULL`, and `Inf`.
*   **Testing for special values:** Use `is.na()`, `is.nan()`, `is.null()`, `is.infinite()`. These functions return a logical vector.
*   **Removing `NA`:** Many functions (`mean`, `sum`, `sd`, etc.) have an `na.rm = TRUE` argument. For more complex cases, `na.omit()` or `complete.cases()` can be used to remove entire rows containing `NA` from a data frame.

```R
x <- c(1, 2, NA, 0/0, 1/0)
# [1]   1   2  NA NaN Inf

is.na(x)       # [1] FALSE FALSE  TRUE  TRUE FALSE (Note: is.na() is TRUE for both NA and NaN)
is.nan(x)      # [1] FALSE FALSE FALSE  TRUE FALSE
is.infinite(x) # [1] FALSE FALSE FALSE FALSE  TRUE

# Calculating mean with and without handling NA
mean(x)          # NA
mean(x, na.rm = TRUE) # Inf (because Inf is still a value)

# Removing NA and NaN to calculate mean of finite numbers
finite_x <- x[is.finite(x)] # is.finite() is FALSE for NA, NaN, Inf
mean(finite_x) # 1.5
```

**10. Discuss the internal architecture of R along with its key computational features.**
*   **Internal Architecture:** R is an interpreted language. At its core is the R interpreter, written in C. The fundamental R objects (like vectors) are C structures. This C backend is why R can be fast when used correctly (i.e., with vectorized operations). When you call `sum(my_vector)`, you are not running a loop in R; you are passing the entire vector to a highly optimized, pre-compiled C function that performs the summation.
*   **Key Computational Features:**
    1.  **Vectorization:** As mentioned, operations are applied to entire vectors at once at the C level, which is much faster than an R-level `for` loop.
    2.  **Lazy Evaluation:** Function arguments are not evaluated until they are actually used inside the function. This can save computation time and is a key feature of functional programming.
    3.  **Copy-on-Modify:** When you modify an object (e.g., `y <- x; y[1] <- 10`), R doesn't immediately create a full copy of `x` for `y`. It waits until the modification happens to make the copy. This is a memory-saving optimization.

### Unit- 2

**11. Write a r code to Implement the Dataframe using R with neat examples**

```R
# --- Creating a Data Frame ---
# Method 1: From vectors
names <- c("Alice", "Bob", "Charlie")
ages <- c(25, 30, 35)
is_student <- c(TRUE, FALSE, TRUE)

students_df <- data.frame(
  student_name = names,
  age = ages,
  full_time = is_student
)

print("Created Data Frame:")
print(students_df)

# --- Inspecting the Data Frame ---
str(students_df)      # Structure of the object
summary(students_df)  # Statistical summary of each column
head(students_df, 2)  # First 2 rows

# --- Accessing Data ---
# Get the 'age' column
print(students_df$age)

# Get the second row
print(students_df[2, ])

# Get Charlie's age
print(students_df[students_df$student_name == "Charlie", "age"])

# --- Modifying the Data Frame ---
# Add a new column
students_df$city <- c("New York", "London", "Paris")

# Change a value
students_df[1, "age"] <- 26

print("Modified Data Frame:")
print(students_df)
```

**12. Illustrate the differences between running code in the console and using R scripts.**
(Similar to 2-mark Q3, but more detailed)

*   **R Console (Interactive):**
    *   **Purpose:** Exploration, debugging, quick calculations.
    *   **Workflow:** Type a command, get immediate feedback. The state (variables) is held in memory but is lost when the session ends.
    *   **Pros:** Immediate, good for testing ideas.
    *   **Cons:** Not reproducible. It's hard to rerun the exact same analysis later.

*   **R Script (`.R` file):**
    *   **Purpose:** Creating a permanent, reproducible, and shareable record of your analysis.
    *   **Workflow:** Write all your code in a text file. You can run the entire script at once or send lines/chunks to the console for execution. The script is saved to disk.
    *   **Pros:** Reproducible, documented, easy to share and version control (with Git).
    *   **Cons:** Less immediate than the console for simple, one-off commands.

**Analogy:** The console is like a whiteboard for scribbling ideas. The script is like a lab notebook where you formally document your entire experiment from start to finish.

**13. Explain file input/output operations in R with examples for numeric, string, and mixed data.**
The best way to handle mixed data (numeric, string) is with data frames and CSV files.

```R
# --- Create a mixed-data data frame ---
mixed_df <- data.frame(
  ID = 1:3,
  Name = c("Product A", "Product B", "Product C"),
  Price = c(19.99, 25.50, 10.00),
  InStock = c(TRUE, FALSE, TRUE),
  stringsAsFactors = FALSE # Important best practice
)

# --- Output to a file (CSV) ---
write.csv(mixed_df, "products.csv", row.names = FALSE)

# --- Input from the file ---
read_df <- read.csv("products.csv")

# --- Verification ---
print("Original Data:")
print(mixed_df)
print("Data Read from File:")
print(read_df)
print("Are they identical?")
print(all.equal(mixed_df, read_df)) # [1] TRUE

# Clean up
file.remove("products.csv")
```

**14. Write a program in R to demonstrate nested loops and conditional statements.**

```R
# Goal: Create a 3x4 matrix and classify each element as "Low", "Mid", or "High"

# Create the matrix
mat <- matrix(c(5, 12, 8, 22, 15, 3, 19, 1, 11, 18, 9, 6), nrow = 3, ncol = 4)

# Create an empty character matrix to store the results
class_mat <- matrix("", nrow = 3, ncol = 4)

# Use nested loops to iterate over each element
for (i in 1:nrow(mat)) {       # Outer loop for rows
  for (j in 1:ncol(mat)) {   # Inner loop for columns
    
    # Use conditional statements to classify the element
    element <- mat[i, j]
    if (element < 10) {
      class_mat[i, j] <- "Low"
    } else if (element >= 10 & element < 20) {
      class_mat[i, j] <- "Mid"
    } else {
      class_mat[i, j] <- "High"
    }
  }
}

print("Original Matrix:")
print(mat)
print("Classification Matrix:")
print(class_mat)
```

**15. Describe different data types in R and how they affect memory allocation.**
(Similar to 2-mark Q13)
The main atomic data types determine the memory usage of vectors.
1.  **`logical`**: `TRUE`/`FALSE`. The most memory-efficient, typically stored as a single byte.
2.  **`integer`**: Whole numbers (created with `L`, e.g., `10L`). Stored as 32-bit integers. More memory-efficient than `numeric` if you only have whole numbers.
3.  **`numeric` (or `double`)**: The default type for numbers. Stored as 64-bit double-precision floating-point numbers. They can represent decimals but use more memory than integers.
4.  **`character`**: Strings. Memory usage is variable and depends on the length of the strings. R has an internal system for managing and reusing strings to save memory.
5.  **`complex`**: For complex numbers. Stored as two 64-bit doubles (one for real, one for imaginary part).

**Memory Hierarchy:** `logical` < `integer` < `numeric` < `complex`. `character` is variable. When you create a vector with mixed types, R coerces all elements to the "highest" type in the hierarchy to ensure type consistency, which can increase memory usage. E.g., `c(1L, 2.5)` will become a `numeric` vector.

**16. Write a program to demonstrate decision making using ifelse() and looping using for and while.**

```R
# --- Decision Making with ifelse() ---
# ifelse() is a vectorized function, great for creating new columns.
scores <- c(85, 48, 92, 77, 34)
results <- ifelse(scores >= 50, "Pass", "Fail")
print(data.frame(scores, results))

# --- Looping with for ---
# Use a for loop to print a message for each result.
for (i in 1:length(results)) {
  print(paste("Student", i, "has a result of:", results[i]))
}

# --- Looping with while ---
# Use a while loop to simulate a process that continues until a condition is met.
# e.g., reduce a budget until it's less than a target.
budget <- 100
target <- 50
expenses <- c(15, 22, 18, 10)
i <- 1

while (budget > target) {
  budget <- budget - expenses[i]
  print(paste("Expense:", expenses[i], " | Remaining Budget:", budget))
  i <- i + 1
}
print("Budget is now below the target.")
```

**17. Discuss various R data types with suitable examples.**
Duplicate of 5-mark Q15.

**18. Write a program to demonstrate decision-making and looping in R.**
Duplicate of 5-mark Q16.

**19. Discuss various Data types in R and provide the suitable examples**
Duplicate of 5-mark Q15.

**20. Explain the different types of control loops in R Programming with neat examples**
The main control loops are `for`, `while`, and `repeat`.
*   **`for` loop:** Iterates over a fixed sequence. Use when you know how many times you need to loop.
*   **`while` loop:** Loops as long as a condition is `TRUE`. Use when the number of iterations is not known in advance.
*   **`repeat` loop:** Creates an infinite loop that must be explicitly exited with `break`. Use when the break condition is complex and best checked inside the loop.

```R
# --- for loop ---
print("For loop:")
for (i in 1:3) {
  print(paste("Iteration", i))
}

# --- while loop ---
print("While loop:")
count <- 1
while (count <= 3) {
  print(paste("Count is", count))
  count <- count + 1
}

# --- repeat loop ---
print("Repeat loop:")
count <- 1
repeat {
  print(paste("Repeat count is", count))
  if (count >= 3) {
    break # Essential to avoid an infinite loop
  }
  count <- count + 1
}
```

### Unit- 3

**21. Discuss creation and manipulation of multi-dimensional arrays with examples.**
A multi-dimensional array is a generalization of a matrix to more than two dimensions.
*   **Creation:** Use the `array()` function, specifying the data vector and the dimensions `dim`.
*   **Manipulation:** Indexing is key. You use `[d1, d2, d3, ...]` to access elements. Leaving a dimension blank selects all elements in that dimension.

```R
# Create a 2x3x2 array (2 rows, 3 cols, 2 "layers")
data_vec <- 1:12
my_array <- array(data_vec, dim = c(2, 3, 2))

print("The full array:")
print(my_array)

# --- Manipulation ---
# 1. Access a single element: row 1, col 3, layer 2
print(my_array[1, 3, 2]) # 11

# 2. Extract a whole matrix (the first layer)
layer1_matrix <- my_array[, , 1]
print("Layer 1:")
print(layer1_matrix)

# 3. Extract a column vector across all layers (col 2)
col2_vector <- my_array[, 2, ]
print("Column 2 from all layers:")
print(col2_vector)
```

**22. Explain vectorized operations and their performance advantages over loops.**
*   **Vectorized Operations:** Applying an operation or function to an entire vector at once, rather than element by element.
*   **How it works:** In R, when you write `a + b` where `a` and `b` are vectors, R doesn't loop through them in R code. Instead, it passes the entire vectors to a highly optimized, pre-compiled C or Fortran function that performs the operation at a much lower level.
*   **Performance Advantage:** This is significantly faster because:
    1.  It avoids the overhead of the R interpreter for each iteration.
    2.  The underlying C/Fortran code can leverage CPU-level optimizations.
    3.  The R code is much more concise and readable.

```R
# Create a large vector
n <- 1e6 # one million
vec <- 1:n

# --- Method 1: Inefficient for loop ---
system.time({
  result_loop <- numeric(n)
  for (i in 1:n) {
    result_loop[i] <- vec[i] * 2
  }
})
# This will be relatively slow.

# --- Method 2: Efficient vectorized operation ---
system.time({
  result_vec <- vec * 2
})
# This will be orders of magnitude faster.
```

**23. Describe special values (NA, NaN, Inf, NULL) in R with examples and proper use-cases.**
(Similar to 5-mark Q9)
*   `NA` (Not Available):
    *   **Use-case:** The most common special value. Represents missing data, e.g., a survey respondent didn't answer a question. `c(25, 30, NA, 45)`.
*   `NaN` (Not a Number):
    *   **Use-case:** Result of an impossible mathematical calculation, like `0/0` or `sqrt(-1)`. It indicates a computational error.
*   `Inf` (Infinity):
    *   **Use-case:** Result of a calculation that exceeds the bounds of standard floating-point numbers, like `1/0` or `exp(1000)`.
*   `NULL`:
    *   **Use-case:** Represents the absence of an object, or an empty object. It's fundamentally different from `NA`. A function might return `NULL` if no result is found. A list element can be removed by assigning `NULL` to it. `list(a=1, b=NULL)` is a list with one element.

**24. Write an R program to create and manipulate a three-dimensional array and extract specific slices.**
Duplicate of 5-mark Q21.

**25. Discuss the role of vector and matrix operations in statistical computations with examples.**
Vector and matrix operations are the foundation of statistical computing, allowing for efficient and elegant expression of complex mathematical formulas.
*   **Vectors:** Used to represent a sample of data for a single variable. Vector operations are used for:
    *   **Descriptive Statistics:** `mean(x)`, `sd(x)`, `sum(x)`.
    *   **Transformations:** `log(x)`, `(x - mean(x)) / sd(x)` (standardization).
*   **Matrices:** Used to represent entire datasets (rows=observations, cols=variables) or mathematical objects like covariance matrices.
    *   **Linear Algebra:** In linear regression, the formula for coefficients is `(X'X)^-1 * X'y`, where `X` is the design matrix and `y` is the response vector. This is computed in R using matrix operations: `solve(t(X) %*% X) %*% t(X) %*% y`.
    *   `t()` is transpose, `%*%` is matrix multiplication, `solve()` is matrix inversion. This is vastly more efficient than solving the system of equations with loops.

**26. Discuss matrix and array manipulations with examples.**
Duplicate of 5-mark Q21.

**27. Describe the process of initializing and working with multi-dimensional arrays with neat examples**
Duplicate of 5-mark Q21.

**28. Explain Add/Delete Element to or from a List with suitable examples**
Duplicate of 3-mark Q17.

**29. Write an R program to create a 3×4×2 array and perform the following operations**
(The question seems incomplete, but I will assume some standard operations.)

```R
# Create a 3x4x2 array
my_array <- array(1:24, dim = c(3, 4, 2))
print("Original Array:")
print(my_array)

# --- Operation 1: Extract the second matrix (layer) ---
matrix_2 <- my_array[, , 2]
print("Second Matrix:")
print(matrix_2)

# --- Operation 2: Calculate the sum of each row across all layers ---
# We use apply() with MARGIN = 1
row_sums <- apply(my_array, 1, sum)
print("Sum of each row:")
print(row_sums)

# --- Operation 3: Replace all values greater than 20 with NA ---
my_array[my_array > 20] <- NA
print("Array with values > 20 replaced by NA:")
print(my_array)
```

**30. Write a program combining vectors, matrices, and lists within a function.**

```R
# This function takes a matrix of scores and a vector of student names,
# and returns a list containing summary statistics and the original data.
analyze_student_scores <- function(score_matrix, student_names) {
  # Calculate average score for each student (row)
  avg_scores <- apply(score_matrix, 1, mean)
  
  # Combine names and average scores into a data frame
  summary_df <- data.frame(
    student = student_names,
    average_score = avg_scores
  )
  
  # Find the overall top score
  top_score <- max(score_matrix)
  
  # Combine everything into a single list to return
  results_list <- list(
    summary_report = summary_df,
    overall_top_score = top_score,
    original_data = list(
      scores = score_matrix,
      names = student_names
    )
  )
  
  return(results_list)
}

# --- Example Usage ---
student_vec <- c("Alice", "Bob", "Charlie")
scores_mat <- matrix(c(88, 92, 85, 90, 95, 89), nrow = 3, ncol = 2)
rownames(scores_mat) <- student_vec
colnames(scores_mat) <- c("Test 1", "Test 2")

# Run the function
analysis <- analyze_student_scores(scores_mat, student_vec)

# Print the results
print(analysis$summary_report)
print(paste("Overall top score was:", analysis$overall_top_score))
```

### Unit- 4

**31. Write an R program to load a Excel and CSV dataset and generate a summary report including missing value count in each column.**
You need the `readxl` package for Excel files.

```R
# Install packages if you don't have them
# install.packages("readxl")
# install.packages("dplyr")

library(readxl)
library(dplyr)

# --- Create dummy files for demonstration ---
# CSV with missing data
csv_data <- data.frame(a = c(1, 2, NA), b = c("x", NA, "z"))
write.csv(csv_data, "my_data.csv", row.names = FALSE)

# Excel with missing data
# write_xlsx(csv_data, "my_data.xlsx") # Requires 'writexl' package

# --- Load the datasets ---
csv_df <- read.csv("my_data.csv")
# excel_df <- read_excel("my_data.xlsx") # How you would read Excel

# --- Generate Summary Report Function ---
generate_summary <- function(df) {
  # Get basic summary
  print("Basic Summary:")
  print(summary(df))
  
  # Count missing values in each column
  missing_counts <- sapply(df, function(col) sum(is.na(col)))
  
  print("Missing Value Counts:")
  print(data.frame(column = names(missing_counts), missing_count = missing_counts))
}

# --- Run the report on the CSV data ---
generate_summary(csv_df)

# Clean up
file.remove("my_data.csv")
```

**32. Explain the steps involved in joining and merging data frames in R with syntax and examples.**
Joining (or merging) is the process of combining two data frames based on the values in one or more common columns (the "key"). The `dplyr` package provides a set of intuitive functions for this, analogous to SQL joins.

1.  **Identify the Data Frames:** You need a "left" data frame (`x`) and a "right" data frame (`y`).
2.  **Identify the Key(s):** Determine the column(s) that link the two tables.
3.  **Choose the Join Type:**
    *   `inner_join()`: Keeps only the rows where the key exists in *both* tables.
    *   `left_join()`: Keeps all rows from the left table (`x`), and adds matching data from the right table (`y`). If there's no match, `NA`s are filled in. This is the most common join.
    *   `right_join()`: Keeps all rows from the right table (`y`).
    *   `full_join()`: Keeps all rows from *both* tables.

```R
library(dplyr)

# Data frames
students <- data.frame(id = 1:3, name = c("Alice", "Bob", "Charlie"))
enrollments <- data.frame(id = c(1, 2, 4), course = c("Math", "History", "Art"))

# --- Left Join (most common) ---
# Get all students, and show their course if they are enrolled.
left_join(students, enrollments, by = "id")
#   id    name  course
# 1  1   Alice    Math
# 2  2     Bob History
# 3  3 Charlie    <NA>

# --- Inner Join ---
# Get only the students who are enrolled in a course.
inner_join(students, enrollments, by = "id")
#   id  name  course
# 1  1 Alice    Math
# 2  2   Bob History
```

**33. Develop a program that reads data from a CSV file, computes mean and median for each column and writes results to a new file.**

```R
# --- 1. Create a dummy CSV file ---
data_to_write <- data.frame(
  var1 = c(10, 12, 15, 22, 30),
  var2 = c(100, 150, 110, 200, NA), # Include a missing value
  var3 = c(5, 8, 2, 9, 7)
)
write.csv(data_to_write, "input_data.csv", row.names = FALSE)

# --- 2. Read the data from the CSV ---
my_data <- read.csv("input_data.csv")

# --- 3. Compute mean and median for each numeric column ---
# Use sapply to loop over columns and compute stats
# We only want to do this for numeric columns
numeric_cols <- sapply(my_data, is.numeric)

means <- sapply(my_data[, numeric_cols], mean, na.rm = TRUE)
medians <- sapply(my_data[, numeric_cols], median, na.rm = TRUE)

# Combine results into a data frame
summary_stats <- data.frame(
  column = names(means),
  mean = means,
  median = medians
)
rownames(summary_stats) <- NULL # Clean up row names

# --- 4. Write the results to a new file ---
write.csv(summary_stats, "summary_report.csv", row.names = FALSE)

# --- 5. Verification ---
print("Summary report written to summary_report.csv:")
print(read.csv("summary_report.csv"))

# --- 6. Clean up ---
file.remove("input_data.csv")
file.remove("summary_report.csv")
```

**34. Write a program to load an Excel or CSV file and summarize its contents.**
Duplicate of 5-mark Q31.

**35. Explain data frame creation, expansion, and merging with examples.**
*   **Creation:** See 5-mark Q11.
*   **Expansion:** Adding new rows or columns.
    *   Add column: `df$new_col <- ...`
    *   Add row: `rbind()` or `dplyr::bind_rows()`.
*   **Merging:** Combining data frames based on a key. See 5-mark Q32.

**36. Explain the purpose and usage of rbind() and cbind() functions in R and Write an R program**
*   **Purpose:** To combine matrices or data frames by rows (`rbind`) or columns (`cbind`). They are simple, direct binding operations that do not use a key.
*   **Usage:**
    *   `rbind(df1, df2)`: Stacks `df2` below `df1`. Column names and order must be identical.
    *   `cbind(df1, df2)`: Pastes `df2` to the right of `df1`. Row counts must be identical.

```R
# --- rbind() example ---
part1 <- data.frame(id = 1:2, name = c("A", "B"))
part2 <- data.frame(id = 3:4, name = c("C", "D"))
full_data_rows <- rbind(part1, part2)
print(full_data_rows)

# --- cbind() example ---
personal_info <- data.frame(id = 1:2, name = c("A", "B"))
contact_info <- data.frame(city = c("NY", "LA"), phone = c("111", "222"))
full_data_cols <- cbind(personal_info, contact_info)
print(full_data_cols)
```

**37. Explain how to analyze a CSV file in R using various built-in statistical functions.**

```R
# 1. Create a sample CSV
sample_df <- data.frame(
  age = c(25, 30, 22, 45, 30, 50),
  salary = c(50000, 60000, 45000, 90000, 62000, 95000)
)
write.csv(sample_df, "employee_data.csv", row.names = FALSE)

# 2. Load the CSV
df <- read.csv("employee_data.csv")

# 3. Analyze using built-in functions

# --- Overall Summary ---
# summary() gives a quick overview of each column (Min, Max, Mean, Median, Quartiles)
print("Overall Summary:")
print(summary(df))

# --- Individual Statistics ---
print(paste("Average Age:", mean(df$age)))
print(paste("Median Salary:", median(df$salary)))
print(paste("Standard Deviation of Age:", sd(df$age)))

# --- Relationships between variables ---
# Correlation between age and salary
correlation <- cor(df$age, df$salary)
print(paste("Correlation between Age and Salary:", correlation))

# --- Linear Model (Regression) ---
# Model how salary changes with age
model <- lm(salary ~ age, data = df)
print("Linear Regression Model Summary:")
print(summary(model))

# Clean up
file.remove("employee_data.csv")
```

### Unit- 5

**38. Describe frequency analysis and visual representation using charts.**
**Frequency analysis** is the process of examining how often different values or categories appear in a dataset.
*   For **categorical data**, this involves creating a frequency table that counts the occurrences of each category.
*   For **continuous data**, this involves grouping the data into bins (intervals) and counting the observations in each bin.

**Visual Representation:**
1.  **Bar Chart:** The primary tool for visualizing the frequency of **categorical data**. Each bar represents a category, and its height represents the frequency.
2.  **Histogram:** The primary tool for visualizing the frequency distribution of **continuous data**. Each bar represents a bin, and its height represents the number of observations falling into that bin.

**39. Describe how to detect data outliers using histogram and boxplot visualizations in R.**
*   **Histogram:** Outliers appear as isolated bars far from the main body of the data. If there's a large gap between the bulk of the bars and one or two bars on the edge, those likely represent outliers.
*   **Boxplot:** Boxplots are specifically designed to identify outliers.
    *   The "box" represents the interquartile range (IQR), containing the middle 50% of the data.
    *   The "whiskers" extend from the box, typically to 1.5 times the IQR.
    *   **Any data points that fall outside the whiskers are plotted as individual points and are considered potential outliers.**

```R
# Introduce an outlier into the 'iris' dataset
data_with_outlier <- iris$Sepal.Width
data_with_outlier[1] <- 10 # Add an outlier

# --- Using a Histogram ---
hist(data_with_outlier, main = "Histogram with Outlier")
# You will see a bar for '10' far away from the others.

# --- Using a Boxplot (more effective) ---
boxplot(data_with_outlier, main = "Boxplot with Outlier")
# The outlier '10' will be clearly shown as a separate point.
```

**40. Explain how to load Excel files in R using appropriate packages and functions.**
The best way to load Excel files (`.xls` or `.xlsx`) is with the `readxl` package, which is part of the Tidyverse. It has no external dependencies (like Java), making it easy to install and use.

**Steps:**
1.  **Install the package:** `install.packages("readxl")`
2.  **Load the package:** `library(readxl)`
3.  **Identify the file path:** Get the path to your Excel file.
4.  **Identify the sheet:** An Excel file can have multiple sheets. You can specify which one to read by name or by number. `excel_sheets()` can list them for you.
5.  **Read the data:** Use the `read_excel()` function.

```R
# You would need an actual Excel file named "my_data.xlsx" for this to run.
# library(readxl)

# # 1. List the sheets in the Excel file
# sheet_names <- excel_sheets("my_data.xlsx")
# print(sheet_names)

# # 2. Read a specific sheet (e.g., the first one)
# my_data <- read_excel("my_data.xlsx", sheet = 1)

# # Or read by name
# # my_data <- read_excel("my_data.xlsx", sheet = "Sheet1")

# # 3. View the data
# head(my_data)
```

**41. Explain the importance of data visualization in detecting data issues and illustrate with an example using ggplot**
Data visualization is crucial for Data Quality Assurance because it allows you to spot problems that are not obvious from summary statistics alone. The famous "Anscombe's Quartet" is the classic example: four datasets with nearly identical statistical properties (mean, variance, correlation) look completely different when plotted.

**Importance:**
*   Detecting **outliers**.
*   Identifying **gaps** or missing ranges in data.
*   Revealing unexpected **relationships** or **patterns**.
*   Assessing data **distribution** (e.g., skewness, bimodality).

**Example with `ggplot2`:**
Imagine we have data on customer transactions. A summary might show a reasonable average transaction amount. But a plot could reveal a data entry error.

```R
library(ggplot2)

# Sample data with a clear data entry error
transactions <- data.frame(
  date = as.Date(c("2023-01-05", "2023-01-06", "1970-01-01", "2023-01-08")),
  amount = c(100, 150, 125, 200)
)

# A summary might not make the error obvious
summary(transactions$date)

# A plot makes the error immediately visible
ggplot(transactions, aes(x = date, y = amount)) +
  geom_point(size = 4) +
  labs(title = "Customer Transactions", x = "Date", y = "Amount") +
  theme_minimal()
# The plot will show one point at the year 1970, far away from the others in 2023.
# This is likely a default 'zero' date from a database, a clear data issue.
```

**42. Explain how Plotly enhances visualization compared to base R graphics.**
`Plotly` enhances visualization by making it **interactive**. While base R graphics and `ggplot2` produce excellent static images, `plotly` converts them into dynamic, web-friendly charts.

**Key Enhancements:**
1.  **Interactivity:** Users can zoom, pan, and select parts of the plot.
2.  **Hover Information:** Tooltips appear when you hover over data points, showing their exact values. This avoids cluttering the plot with labels.
3.  **Toggling Series:** In plots with multiple groups (e.g., a line chart with three colored lines), users can click on the legend to hide or show specific series.
4.  **Web-Native:** The output is HTML/JavaScript, so it can be easily embedded in websites, R Markdown documents, and Shiny dashboards.

In short, `plotly` moves visualization from a static report to an interactive exploration tool.

**43. Explain descriptive statistical functions in R (mean, median, SD, correlation) with examples.**
Descriptive statistics summarize the central tendency, dispersion, and relationship of variables.
*   `mean()`: The average value. Sum of values divided by the count of values. Sensitive to outliers.
*   `median()`: The middle value of a sorted dataset. If the count is even, it's the average of the two middle values. Robust to outliers.
*   `sd()`: Standard Deviation. A measure of how spread out the data is from the mean.
*   `cor()`: Correlation coefficient. Measures the strength and direction of a linear relationship between two variables. Ranges from -1 (perfect negative correlation) to +1 (perfect positive correlation). 0 means no linear correlation.

```R
# Sample data
ages <- c(22, 25, 30, 35, 80) # 80 is an outlier
salaries <- c(50, 55, 65, 80, 150)

# --- Central Tendency ---
mean(ages)   # 38.4 (pulled up by the outlier)
median(ages) # 30 (unaffected by the outlier)

# --- Dispersion ---
sd(ages) # 22.5 (high due to the outlier)

# --- Relationship ---
cor(ages, salaries) # 0.98, a strong positive correlation
```

**44. Discuss how to detect data issues using visualization in R.**
Duplicate of 5-mark Q41.

**45. Explain how visual inspection helps in detecting data quality issues.**
Duplicate of 5-mark Q41.

**46. Illustrate the use of density plots and boxplots for analyzing data distribution.**
Both plots help understand a variable's distribution, but they highlight different aspects.
*   **Density Plot:** Excellent for seeing the "shape" of the distribution. You can easily identify:
    *   **Modality:** Number of peaks (unimodal, bimodal).
    *   **Skewness:** Is the data symmetric or does it have a long tail?
*   **Boxplot:** Excellent for a five-number summary and identifying outliers. It clearly shows:
    *   **Median:** The line inside the box.
    *   **IQR:** The height of the box (middle 50% of data).
    *   **Range:** The extent of the whiskers.
    *   **Outliers:** Individual points beyond the whiskers.

```R
library(ggplot2)
library(patchwork) # For combining plots

# Use the 'diamonds' dataset
p1 <- ggplot(diamonds, aes(x = price)) +
  geom_density(fill = "lightblue") +
  ggtitle("Density Plot of Diamond Prices") +
  labs(subtitle = "Shows strong right-skew and one major peak")

p2 <- ggplot(diamonds, aes(y = price)) +
  geom_boxplot(fill = "lightgreen") +
  ggtitle("Boxplot of Diamond Prices") +
  labs(subtitle = "Clearly shows median, IQR, and many outliers")

# Display plots side-by-side
p1 + p2
```
The density plot shows the price is heavily skewed right. The boxplot makes the median and quartiles explicit and highlights the vast number of high-priced outliers.

