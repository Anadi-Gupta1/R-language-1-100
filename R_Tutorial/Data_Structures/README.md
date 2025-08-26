---
title: "Data Structures in R - Complete Guide"
author: "R Tutorial"
output: html_document
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
```

# 📊 Data Structures in R - Complete Learning Path

## Welcome to Advanced Data Structures

This section covers all essential data structures in R, from basic vectors to complex multi-dimensional arrays. Master these foundational concepts to become proficient in data manipulation, statistical analysis, and scientific computing with R.

## 🎯 Learning Path

### **Foundation Level** 
Start here if you're new to R data structures:

1. **[Vectors](./R_Vectors.Rmd)** 📈
   - One-dimensional data collections
   - Numeric, character, logical vectors
   - Indexing, subsetting, and operations
   - Vector arithmetic and functions

2. **[Lists](./R_Lists.Rmd)** 📋  
   - Flexible multi-type containers
   - Nested data structures
   - Named and unnamed lists
   - List operations and applications

### **Intermediate Level**
Build on foundation knowledge:

3. **[Matrices](./R_Matrices.Rmd)** 🔢
   - Two-dimensional homogeneous data
   - Matrix creation and manipulation
   - Linear algebra operations
   - Mathematical applications

4. **[Arrays](./R_Arrays.Rmd)** 📦
   - Multi-dimensional data structures
   - 3D, 4D, and higher dimensions
   - Scientific and business applications
   - Complex data analysis

5. **[Factors](./R_Factors.Rmd)** 🏷️
   - Categorical data management
   - Nominal and ordinal factors
   - Statistical analysis preparation
   - Level manipulation and ordering

### **Advanced Level**
Comprehensive data management:

6. **[Data Frames](./R_Data_Frames.Rmd)** 📊
   - Mixed-type tabular data
   - Database-like operations
   - Data analysis workflows
   - Integration with other structures

## 📚 Quick Reference Guide

```{r data_structures_overview}
cat("=== R Data Structures Overview ===\n\n")

# Create comparison table
structures_comparison <- data.frame(
  Structure = c("Vector", "List", "Matrix", "Array", "Factor", "Data Frame"),
  Dimensions = c("1D", "1D", "2D", "3D+", "1D", "2D"),
  Data_Types = c("Homogeneous", "Heterogeneous", "Homogeneous", "Homogeneous", "Categorical", "Heterogeneous"),
  Main_Use = c("Sequences", "Collections", "Linear Algebra", "Multi-dim Analysis", "Categories", "Data Tables"),
  Creation = c("c()", "list()", "matrix()", "array()", "factor()", "data.frame()"),
  Indexing = c("[i]", "[[i]] or [i]", "[i,j]", "[i,j,k,...]", "[i]", "[i,j] or $col"),
  stringsAsFactors = FALSE
)

print(structures_comparison)
```

## 🔍 Structure Selection Guide

```{r structure_selection}
cat("=== When to Use Each Structure ===\n\n")

use_cases <- list(
  "Vector" = c(
    "• Simple sequences of same-type data",
    "• Mathematical calculations", 
    "• Index positions",
    "• Single-variable datasets"
  ),
  
  "List" = c(
    "• Mixed data types in one container",
    "• Complex nested structures",
    "• Function results with multiple outputs",
    "• Flexible data organization"
  ),
  
  "Matrix" = c(
    "• Mathematical operations and linear algebra", 
    "• Image and signal processing",
    "• Correlation and covariance matrices",
    "• Grid-based calculations"
  ),
  
  "Array" = c(
    "• Multi-dimensional scientific data",
    "• Time series with multiple variables",
    "• Business intelligence dashboards", 
    "• Complex experimental designs"
  ),
  
  "Factor" = c(
    "• Categorical variables for analysis",
    "• Survey responses and ratings",
    "• Statistical modeling",
    "• Data visualization groupings"
  ),
  
  "Data Frame" = c(
    "• Standard data analysis",
    "• CSV/database-like data",
    "• Mixed variable types",
    "• Most common data structure"
  )
)

for(structure in names(use_cases)) {
  cat(structure, ":\n")
  for(use_case in use_cases[[structure]]) {
    cat("  ", use_case, "\n")
  }
  cat("\n")
}
```

## 🛠️ Essential Functions by Structure

```{r essential_functions}
cat("=== Essential Functions by Data Structure ===\n\n")

# Vector functions
cat("VECTOR FUNCTIONS:\n")
vector_funcs <- c("c()", "length()", "names()", "sort()", "rev()", "unique()", "which()", "sum()", "mean()", "range()")
cat(paste(vector_funcs, collapse = ", "), "\n\n")

# List functions  
cat("LIST FUNCTIONS:\n")
list_funcs <- c("list()", "length()", "names()", "unlist()", "lapply()", "sapply()", "str()", "is.list()")
cat(paste(list_funcs, collapse = ", "), "\n\n")

# Matrix functions
cat("MATRIX FUNCTIONS:\n")
matrix_funcs <- c("matrix()", "dim()", "t()", "%*%", "solve()", "det()", "eigen()", "rowSums()", "colSums()")
cat(paste(matrix_funcs, collapse = ", "), "\n\n")

# Array functions
cat("ARRAY FUNCTIONS:\n")
array_funcs <- c("array()", "dim()", "dimnames()", "aperm()", "apply()", "which()", "abind()")
cat(paste(array_funcs, collapse = ", "), "\n\n")

# Factor functions
cat("FACTOR FUNCTIONS:\n")
factor_funcs <- c("factor()", "levels()", "nlevels()", "ordered()", "droplevels()", "table()", "cut()")
cat(paste(factor_funcs, collapse = ", "), "\n\n")

# Data frame functions
cat("DATA FRAME FUNCTIONS:\n")
df_funcs <- c("data.frame()", "names()", "str()", "summary()", "head()", "tail()", "merge()", "subset()")
cat(paste(df_funcs, collapse = ", "), "\n\n")
```

## 🎲 Practical Examples

```{r practical_examples}
cat("=== Quick Practical Examples ===\n\n")

# Vector example
cat("VECTOR - Simple sequence:\n")
temperatures <- c(23.5, 25.1, 22.8, 26.3, 24.7)
cat("Temperatures:", temperatures, "\n")
cat("Average:", mean(temperatures), "\n\n")

# List example  
cat("LIST - Mixed data container:\n")
student <- list(name = "Alice", age = 22, grades = c(85, 92, 78), passed = TRUE)
cat("Student name:", student$name, "\n")
cat("Grade average:", mean(student$grades), "\n\n")

# Matrix example
cat("MATRIX - 2D numerical data:\n")
sales_matrix <- matrix(c(100, 120, 90, 110, 130, 95), nrow = 2, ncol = 3)
rownames(sales_matrix) <- c("Q1", "Q2")
colnames(sales_matrix) <- c("Product_A", "Product_B", "Product_C")
print(sales_matrix)
cat("Total sales:", sum(sales_matrix), "\n\n")

# Factor example
cat("FACTOR - Categorical data:\n")
satisfaction <- factor(c("High", "Medium", "Low", "High", "Medium"), 
                      levels = c("Low", "Medium", "High"), ordered = TRUE)
print(table(satisfaction))
cat("\n")

# Data frame example
cat("DATA FRAME - Mixed data table:\n")
employees <- data.frame(
  Name = c("John", "Sarah", "Mike"),
  Department = factor(c("IT", "HR", "Sales")),
  Salary = c(75000, 68000, 72000),
  Remote = c(TRUE, FALSE, TRUE)
)
print(employees)
```

## 📈 Performance Considerations

```{r performance_guide}
cat("=== Performance and Memory Guide ===\n\n")

performance_guide <- data.frame(
  Structure = c("Vector", "List", "Matrix", "Array", "Factor", "Data Frame"),
  Memory_Efficiency = c("High", "Medium", "High", "Medium", "High", "Medium"),
  Access_Speed = c("Fast", "Fast", "Fast", "Medium", "Fast", "Medium"),
  Modification_Speed = c("Medium", "Fast", "Slow", "Slow", "Medium", "Medium"),
  Best_Size = c("Any", "Small-Medium", "Large", "Medium", "Any", "Medium-Large"),
  stringsAsFactors = FALSE
)

print(performance_guide)

cat("\nPerformance Tips:\n")
tips <- c(
  "• Pre-allocate vectors and matrices when size is known",
  "• Use factors for categorical data to save memory", 
  "• Avoid growing data structures in loops",
  "• Use vectorized operations instead of loops",
  "• Consider data.table for very large data frames",
  "• Use appropriate data types (integer vs numeric)"
)

for(tip in tips) {
  cat(tip, "\n")
}
```

## 🔄 Conversion Between Structures

```{r conversion_guide}
cat("=== Structure Conversion Guide ===\n\n")

cat("Common conversions:\n")
conversions <- list(
  "Vector → List" = "as.list(vector)",
  "Vector → Matrix" = "matrix(vector, nrow=n, ncol=m)", 
  "Vector → Factor" = "factor(vector)",
  "List → Vector" = "unlist(list)",
  "List → Data Frame" = "data.frame(list)",
  "Matrix → Vector" = "as.vector(matrix)",
  "Matrix → Data Frame" = "as.data.frame(matrix)",
  "Array → Matrix" = "matrix(array, nrow=n)",
  "Factor → Character" = "as.character(factor)",
  "Factor → Numeric" = "as.numeric(as.character(factor))",
  "Data Frame → Matrix" = "as.matrix(data.frame)",
  "Data Frame → List" = "as.list(data.frame)"
)

for(conversion in names(conversions)) {
  cat(sprintf("%-20s: %s\n", conversion, conversions[[conversion]]))
}
```

## 🎯 Learning Path Recommendations

```{r learning_recommendations}
cat("=== Personalized Learning Paths ===\n\n")

paths <- list(
  "Beginner (New to R)" = c(
    "1. Start with Vectors - learn basic data handling",
    "2. Move to Data Frames - most common structure",
    "3. Learn Factors - essential for analysis",
    "4. Explore Lists - understand flexibility",
    "5. Try Matrices - if doing math/statistics", 
    "6. Advanced: Arrays - for complex data"
  ),
  
  "Data Analyst" = c(
    "1. Master Data Frames - your daily tool",
    "2. Understand Factors - for categorical analysis", 
    "3. Learn Vectors - for calculations",
    "4. Explore Lists - for complex results",
    "5. Matrices - for correlations/statistics",
    "6. Arrays - for advanced analytics"
  ),
  
  "Scientist/Researcher" = c(
    "1. Start with Vectors and Matrices - math foundation",
    "2. Learn Arrays - multi-dimensional data",
    "3. Master Data Frames - experimental data",
    "4. Use Factors - experimental conditions",
    "5. Explore Lists - complex model outputs",
    "6. Advanced applications in your field"
  ),
  
  "Statistician" = c(
    "1. Master all structures - complete toolkit",
    "2. Focus on Factors - categorical analysis",
    "3. Excel at Matrices - statistical computations", 
    "4. Use Data Frames - standard datasets",
    "5. Leverage Arrays - complex designs",
    "6. Integrate Lists - model results"
  )
)

for(path_name in names(paths)) {
  cat(path_name, ":\n")
  for(step in paths[[path_name]]) {
    cat("  ", step, "\n")
  }
  cat("\n")
}
```

## 📖 Additional Resources

```{r additional_resources}
cat("=== Additional Learning Resources ===\n\n")

resources <- list(
  "Practice Datasets" = c(
    "• Built-in: mtcars, iris, diamonds",
    "• Use data() to see all available datasets",
    "• Create your own with sample() and rnorm()"
  ),
  
  "Helpful Packages" = c(
    "• dplyr: Advanced data frame manipulation",
    "• data.table: High-performance data frames", 
    "• tidyr: Data reshaping and cleaning",
    "• forcats: Advanced factor operations"
  ),
  
  "Practice Tips" = c(
    "• Work through examples in each tutorial",
    "• Try modifying example code",
    "• Use real data from your field",
    "• Practice conversions between structures"
  )
)

for(resource_type in names(resources)) {
  cat(resource_type, ":\n")
  for(item in resources[[resource_type]]) {
    cat("  ", item, "\n")
  }
  cat("\n")
}
```

---

## 🗂️ Tutorial Navigation

| Tutorial | Level | Focus | Key Functions |
|----------|--------|-------|---------------|
| **[Vectors](./R_Vectors.Rmd)** | Beginner | 1D sequences | `c()`, `length()`, `names()` |
| **[Lists](./R_Lists.Rmd)** | Beginner | Flexible containers | `list()`, `[[]]`, `lapply()` |  
| **[Matrices](./R_Matrices.Rmd)** | Intermediate | 2D math data | `matrix()`, `%*%`, `t()` |
| **[Arrays](./R_Arrays.Rmd)** | Intermediate | Multi-dimensional | `array()`, `apply()`, `dim()` |
| **[Factors](./R_Factors.Rmd)** | Intermediate | Categories | `factor()`, `levels()`, `table()` |
| **[Data Frames](./R_Data_Frames.Rmd)** | Advanced | Data tables | `data.frame()`, `merge()`, `subset()` |

---

## Navigation Links

- **Home**: [Tutorial Home](../R_Home.Rmd) - Return to main menu
- **Previous Section**: [Control Structures](../Control_Structures/) - Programming logic
- **Next Section**: [Functions](../Functions/) - Custom functions and programming

---

*Master these data structures to unlock the full power of R for data analysis, statistical computing, and scientific research!* 🚀
