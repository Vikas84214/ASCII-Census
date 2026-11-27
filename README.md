#include <bits/stdc++.h>
using namespace std;

struct House {
    int top, left, bottom, right;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int R, C;
    cin >> R >> C;

    vector<string> grid(R);
    for (int i = 0; i < R; ++i)
        cin >> grid[i];

    // Horizontal prefix:
    // Count characters that are NOT valid horizontal walls (+ or -).
    vector<vector<int>> hBad(R, vector<int>(C + 1, 0));

    for (int r = 0; r < R; ++r) {
        for (int c = 0; c < C; ++c) {
            hBad[r][c + 1] = hBad[r][c] +
                (grid[r][c] != '+' && grid[r][c] != '-');
        }
    }

    // Vertical prefix:
    // Count characters that are NOT valid vertical walls (+ or |).
    vector<vector<int>> vBad(C, vector<int>(R + 1, 0));

    for (int c = 0; c < C; ++c) {
        for (int r = 0; r < R; ++r) {
            vBad[c][r + 1] = vBad[c][r] +
                (grid[r][c] != '+' && grid[r][c] != '|');
        }
    }

    vector<House> houses;

    // Find all closed rectangular houses.
    for (int top = 0; top < R - 2; ++top) {

        for (int bottom = top + 2; bottom < R; ++bottom) {

            for (int left = 0; left < C - 2; ++left) {

                if (grid[top][left] != '+' ||
                    grid[bottom][left] != '+')
                    continue;

                // Left boundary must be entirely valid.
                if (vBad[left][bottom + 1] -
                    vBad[left][top] != 0)
                    continue;

                for (int right = left + 2; right < C; ++right) {

                    if (grid[top][right] != '+' ||
                        grid[bottom][right] != '+')
                        continue;

                    // Top and bottom boundaries
                    if (hBad[top][right + 1] -
                        hBad[top][left] != 0)
                        continue;

                    if (hBad[bottom][right + 1] -
                        hBad[bottom][left] != 0)
                        continue;

                    // Right boundary
                    if (vBad[right][bottom + 1] -
                        vBad[right][top] != 0)
                        continue;

                    houses.push_back({
                        top, left, bottom, right
                    });
                }
            }
        }
    }

    // Count people strictly inside houses.
    int answer = 0;

    for (int r = 0; r + 2 < R; ++r) {

        for (int c = 0; c + 2 < C; ++c) {

            // Exact person pattern:
            // .O.
            // /|\
            // /.\

            if (grid[r][c] != '.' ||
                grid[r][c + 1] != 'O' ||
                grid[r][c + 2] != '.')
                continue;

            if (grid[r + 1][c] != '/' ||
                grid[r + 1][c + 1] != '|' ||
                grid[r + 1][c + 2] != '\\')
                continue;

            if (grid[r + 2][c] != '/' ||
                grid[r + 2][c + 1] != '.' ||
                grid[r + 2][c + 2] != '\\')
                continue;

            // Is this person inside at least one house?
            bool inside = false;

            for (const House &h : houses) {

                if (r > h.top &&
                    r + 2 < h.bottom &&
                    c > h.left &&
                    c + 2 < h.right) {

                    inside = true;
                    break;
                }
            }

            if (inside)
                ++answer;
        }
    }

    cout << answer;
    return 0;
}
