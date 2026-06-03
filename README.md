# Inventary-management-system-
#include <stdio.h>
#include <string.h>

struct product {
    int id;
    char name[30];
    int quantity;
    float price;
};

int main() {
    struct product p[50];
    int n = 0, choice, i, id, qty;
    float total;

    do {
        printf("\n\n--- Inventory Management System ---\n");
        printf("1. Add Product\n");
        printf("2. View Products\n");
        printf("3. Update Stock\n");
        printf("4. Sell Product\n");
        printf("5. Low Stock Alert\n");
        printf("6. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {

        case 1:
            if (n >= 50) {
                printf("Inventory Full!\n");
                break;
            }

            printf("Enter Product ID: ");
            scanf("%d", &p[n].id);

            printf("Enter Product Name: ");
            scanf(" %[^\n]", p[n].name);

            printf("Enter Quantity: ");
            scanf("%d", &p[n].quantity);

            printf("Enter Price: ");
            scanf("%f", &p[n].price);

            n++;
            printf("Product Added Successfully!\n");
            break;

        case 2:
            if (n == 0) {
                printf("No products available!\n");
                break;
            }

            printf("\nID\tName\t\tQuantity\tPrice\n");
            printf("--------------------------------------------------\n");
            for (i = 0; i < n; i++) {
                printf("%d\t%-15s\t%d\t\t%.2f\n",
                       p[i].id, p[i].name, p[i].quantity, p[i].price);
            }
            break;

        case 3: {
            int found = 0;

            printf("Enter Product ID to update stock: ");
            scanf("%d", &id);

            for (i = 0; i < n; i++) {
                if (p[i].id == id) {
                    printf("Enter new quantity: ");
                    scanf("%d", &p[i].quantity);
                    printf("Stock Updated Successfully!\n");
                    found = 1;
                    break;
                }
            }

            if (!found) {
                printf("Product not found!\n");
            }
            break;
        }

        case 4: {
            int found = 0;

            printf("Enter Product ID to sell: ");
            scanf("%d", &id);

            printf("Enter quantity to sell: ");
            scanf("%d", &qty);

            for (i = 0; i < n; i++) {
                if (p[i].id == id) {
                    found = 1;

                    if (p[i].quantity >= qty) {
                        total = qty * p[i].price;
                        p[i].quantity -= qty;
                        printf("Bill Amount: %.2f\n", total);
                    } else {
                        printf("Insufficient stock!\n");
                    }
                    break;
                }
            }

            if (!found) {
                printf("Product not found!\n");
            }
            break;
        }

        case 5: {
            int lowFound = 0;  // ✅ moved inside block safely

            if (n == 0) {
                printf("No products available!\n");
                break;
            }

            printf("\nLow Stock Products (Qty < 5):\n");

            for (i = 0; i < n; i++) {
                if (p[i].quantity < 5) {
                    printf("%s (Qty: %d)\n", p[i].name, p[i].quantity);
                    lowFound = 1;
                }
            }

            if (!lowFound) {
                printf("No low stock products!\n");
            }
            break;
        }

        case 6:
            printf("Exiting Program...\n");
            break;

        default:
            printf("Invalid Choice!\n");
        }

    } while (choice != 6);

    return 0;
}
