/**
 * Note: The returned array must be malloced, assume caller calls free().
 */
int* runningSum(int* nums, int numsSize, int* returnSize) {
    int* result = (int*)malloc(numsSize * sizeof(int));

    int total = 0;
    for (int i = 0; i < numsSize; i++) {
        total = total + nums[i];
        result[i] = total;
    }

    *returnSize = numsSize;
    return result;
}
