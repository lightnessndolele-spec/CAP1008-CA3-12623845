/**
 * Note: The returned array must be malloced, assume caller calls free().
 */
char** fizzBuzz(int n, int* returnSize) {
    *returnSize = n;

    char** result = malloc(n * sizeof(char*));
    if (result == NULL && n > 0) {
        *returnSize = 0;
        return NULL;
    }

    for (int i = 1; i <= n; i++) {
        const char* value;

        if (i % 15 == 0)
            value = "FizzBuzz";
        else if (i % 3 == 0)
            value = "Fizz";
        else if (i % 5 == 0)
            value = "Buzz";
        else {
            char number[12];
            snprintf(number, sizeof(number), "%d", i);
            result[i - 1] = malloc(strlen(number) + 1);
            if (result[i - 1] == NULL) {
                for (int j = 0; j < i - 1; j++)
                    free(result[j]);
                free(result);
                *returnSize = 0;
                return NULL;
            }
            strcpy(result[i - 1], number);
            continue;
        }

        result[i - 1] = malloc(strlen(value) + 1);
        if (result[i - 1] == NULL) {
            for (int j = 0; j < i - 1; j++)
                free(result[j]);
            free(result);
            *returnSize = 0;
            return NULL;
        }
        strcpy(result[i - 1], value);
    }

    return result;
}
