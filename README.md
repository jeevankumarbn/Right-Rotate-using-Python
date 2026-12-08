n, k =map(int, input().split())
arr = list(map(int, input().split()))

k = k % n

rotated_arr = []
for i in range(n - k, n):
    rotated_arr.append(arr[i])
    print(rotated_arr)
for i in range(0, n - k):
    rotated_arr.append(arr[i])
    

print(*rotated_arr)
