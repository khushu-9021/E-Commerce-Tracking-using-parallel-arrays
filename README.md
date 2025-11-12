# E-Commerce-Tracking-using-parallel-arrays
To design and implement a fundamental e-commerce tracking system in the C programming language using parallel arrays .
      
     #include <stdio.h>
     #include <string.h>
     int main() {
    int order_ids[4] = {101, 102, 103, 104};
     char status[4][11] = {"Processing", "Shipped", "Delivered", "Cancelled"};
       int search_id;
       int found_index =-1;
       int n=4;
    printf("Enter the id: ");
    if (scanf("%d", &search_id) != 1) {
        printf("Invalid input\n");
        return 0;
    }
   
    for (int i = 0; i <n; i++) {
        if (order_ids[i] == search_id) {
            found_index = i;
            break;
        }
    }

    printf("--- E-Commerce Order Tracking System ---\n");

    if (found_index != -1) {
        printf("Order %d Status: %s\n", search_id, status[found_index]);
    } else {
        printf("Order %d not found.\n", search_id);
    }
   
    return 0;
     }
    
