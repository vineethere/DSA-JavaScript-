https://leetcode.com/problems/merge-intervals/

/**
 * @param {number[][]} intervals
 * @return {number[][]}
 */
var merge = function (intervals) {
    let sortedArr = intervals.sort((a, b) =>
        a[0] - b[0]
    )
    // return sortedArr;
    
    let main = [...intervals];
    let n=main.length;
    for(let i=0;i<=n-2;i++){
        if(main[i+1][0] <= main[i][1]){
            main[i] = [ Math.min(main[i][0],main[i+1][0]) ,  Math.max(main[i+1][1] , main[i][1]) ]
            main.splice(i+1,1);
            i--;
        }
        n=main.length;
    }

    return main;
};
