# 🧪 Use Case: Analyze a Mini CSV Dataset Using Linux Text Utilities

This example demonstrates how to use `grep`, `awk`, `cut`, `sort`, and `uniq` to analyze a CSV file from the command line.

---

## 📁 Dataset: `students.csv`

Create a file named `students.csv` with the following content:

```csv
Name,Dept,Marks
Alice,CS,85
Bob,Math,72
Charlie,CS,95
David,Physics,60
Eve,CS,72
Frank,Math,85
Grace,Physics,95 


1. grep – Find Students from CS Department
bash
Copy
Edit
grep "CS" students.csv
Output:

Copy
Edit
Alice,CS,85
Charlie,CS,95
Eve,CS,72
🧠 grep is great for quick filtering.

🧱 2. awk – Extract Names and Marks of CS Students
bash
Copy
Edit
grep "CS" students.csv | awk -F',' '{print $1, $3}'
Output:

nginx
Copy
Edit
Alice 85
Charlie 95
Eve 72
-F',' tells awk that the fields are comma-separated.
$1, $2, $3 refer to Name, Dept, and Marks respectively.

🧮 3. awk – Calculate Average Marks
bash
Copy
Edit
awk -F',' 'NR>1 {sum+=$3; count++} END {print "Average:", sum/count}' students.csv
Output:

makefile
Copy
Edit
Average: 80.5714
NR>1 skips the header row.

sum+=$3 adds up marks.

count++ keeps track of number of rows.

📊 4. cut + sort + uniq – Count Students in Each Department
bash
Copy
Edit
cut -d',' -f2 students.csv | tail -n +2 | sort | uniq -c
Output:

javascript
Copy
Edit
      3 CS
      2 Math
      2 Physics
Breakdown:
cut -d',' -f2: Extracts the Dept column.

tail -n +2: Skips the header row.

sort | uniq -c: Groups and counts each department.

🏅 5. awk – Highest Marks per Department
bash
Copy
Edit
awk -F',' 'NR>1 {
  if($3 > max[$2]) {
    max[$2]=$3;
    name[$2]=$1
  }
} END {
  for (d in max) print d, name[d], max[d]
}' students.csv
Output:

javascript
Copy
Edit
CS Charlie 95
Math Frank 85
Physics Grace 95
🧠 Shows the top scorer per department using associative arrays.

🧪 Bonus: Sort All Students by Marks (Descending)
bash
Copy
Edit
tail -n +2 students.csv | sort -t',' -k3 -nr
Output:

javascript
Copy
Edit
Charlie,CS,95
Grace,Physics,95
Alice,CS,85
Frank,Math,85
Bob,Math,72
Eve,CS,72
David,Physics,60
Options explained:
-t',': Sets comma as delimiter.

-k3: Sorts by 3rd column (Marks).

-n: Numeric sort.

-r: Reverse (highest to lowest).


