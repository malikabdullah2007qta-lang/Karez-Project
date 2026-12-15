#include <iomanip>
#include <iostream>
using namespace std;

const int MAX_ROWS = 25;
const int MAX_COLS = 25;
const int MAX_RES = 12;
const int MAX_TEXT = 101;
const long long SIG_MOD = 1000000007;
const long long WALK_MOD = 1000003;

// --- Part 0 & 1 Prototypes ---
void appendSig(long long &sigVal, long long itemVal);
void computeAllParams(long long cmsId, int &N, int &PCT, int &VAR, int &M, int &Q,
                      int &R, int &C, int &SM, int &DIR, int &KW, int &KB, int &NR, int &K);
void showPart0(int N, int PCT, int VAR, int M, int Q, int R, int C,
               int SM, int DIR, int KW, int KB, int NR, int K, long long &p0Sig);
long long nextRand(long long &rngState);
long long randRange(long long &rngState, int lowVal, int highVal);
void initPartRng(long long &rngState, long long cmsId, int partNum);
bool hasSameCode(const char firstChar[], const char secondChar[], const int codeNum[],
                 char ch1, char ch2, int numVal, int limit);
void buildMohallas(long long &rngState, long long cmsId, int N, char mType[],
                   int mSize[], long long mDemand[], char firstChar[], char secondChar[],
                   int codeNum[], int locRow[], int locCol[], long long &totalDemand);
void showPart1(int N, const char mType[], const int mSize[], const long long mDemand[],
               const char firstChar[], const char secondChar[], const int codeNum[],
               const int locRow[], const int locCol[], long long totalDemand, long long &p1Sig);

// --- Part 2 Prototypes ---
int getTypeRank(char tChar);
bool checkOrderA(int idxA, int idxB, const char mType[], const long long mDemand[], int VAR);
void policyA(int N, int VAR, long long availWater, const char mType[],
             const long long mDemand[], int serveOrder[], long long giveA[]);
void policyB(int itemCount, long long availWater, long long totalDem,
             const long long itemDemand[], long long giveB[]);
void policyC(int N, long long availWater, const char mType[],
             const long long mDemand[], long long giveC[]);
void calcPolicyStats(int N, const long long mDemand[], const long long giveArr[],
                     int &fullCnt, int &zeroCnt, int &minPct, int &avgPct);
void sortDemandCopy(int N, const long long mDemand[], long long sortedDem[]);
int binSearchCount(int N, const long long sortedDem[], long long targetX, int &cmpCnt);
int linSearchCount(int N, const long long sortedDem[], long long targetX, int &cmpCnt);
void runSearchChecks(int N, long long availWater, const long long mDemand[], long long &p2Sig);
void showPart2(int N, int PCT, int VAR, long long totalDemand, const char mType[],
               const long long mDemand[], long long &p2Sig);

// --- Part 3 Prototypes ---
void searchTanker(int version, int pos, int limit, int cap, const int reqLitres[],
                  const int reqPri[], const int suffixPri[], int usedL, int usedP,
                  int curChosen[], int &bestPri, int &bestLitres,
                  int bestChosen[], long long &callCnt);
void showPart3(long long &rngState, long long cmsId, int M, int Q, long long &p3Sig);

// --- Part 4 Prototypes ---
int intAbs(int val);
void loadDirSteps(int DIR, int dRow[], int dCol[]);
void createValleyGrid(long long &rngState, long long cmsId, int R, int C, int SM,
                      int KW, int KB, int heightGrid[][MAX_COLS],
                      int cellKind[][MAX_COLS], int rainGrid[][MAX_COLS]);
void traceSinkMemo(int row, int col, int R, int C, int DIR, const int heightGrid[][MAX_COLS],
                   const int cellKind[][MAX_COLS], int memoRow[][MAX_COLS],
                   int memoCol[][MAX_COLS], int &sinkRow, int &sinkCol, long long &callCnt);
void traceSinkPlain(int row, int col, int R, int C, int DIR, const int heightGrid[][MAX_COLS],
                    const int cellKind[][MAX_COLS], int &sinkRow, int &sinkCol, long long &callCnt);
void buildBasins(int R, int C, int DIR, const int heightGrid[][MAX_COLS],
                 const int cellKind[][MAX_COLS], const int rainGrid[][MAX_COLS],
                 char basinGrid[][MAX_COLS], int sinkRows[], int sinkCols[],
                 int basinCells[], long long basinLitres[], int &basinTotal,
                 long long &memoCalls, long long &plainCalls);
void displayBasinMaps(int R, int C, int DIR, const int heightGrid[][MAX_COLS],
                      const int cellKind[][MAX_COLS], const char basinGrid[][MAX_COLS],
                      const int sinkRows[], const int sinkCols[], const int basinCells[],
                      const long long basinLitres[], int basinTotal,
                      long long memoCalls, long long plainCalls);
void showPart4(long long &rngState, long long cmsId, int R, int C, int SM, int DIR,
               int KW, int KB, int heightGrid[][MAX_COLS], int cellKind[][MAX_COLS],
               int rainGrid[][MAX_COLS], char basinGrid[][MAX_COLS], int sinkRows[],
               int sinkCols[], int basinCells[], long long basinLitres[],
               int &basinTotal, long long &p4Sig);
void testCustomMap(int R, int C, int DIR);

// --- Part 5 Prototypes ---
void multMatrices(int n, const long long matA[][MAX_RES],
                  const long long matB[][MAX_RES], long long matOut[][MAX_RES]);
void powerMatrixRec(int n, const long long matA[][MAX_RES], int expK,
                    long long matPow[][MAX_RES], int &multCnt);
long long detMatrixRec(int sizeS, const long long matM[][MAX_RES], long long &callCnt);
void dfsVisit(int node, int n, const int adjMat[][MAX_RES], int visited[]);
void searchPipeSubsets(int edgeIdx, int picked, int n, int edgeTotal,
                       const int edgeU[], const int edgeV[], int adjMat[][MAX_RES],
                       long long &subsetCnt, long long &treeCnt);
void showPart5(long long &rngState, long long cmsId, int NR, int K, long long &p5Sig);
void testCustomPipes(int n, int m);

// --- Part 6 Prototypes ---
bool sameText(const char strA[], const char strB[]);
bool readNonNegInt(const char txt[], long long &outVal);
void buildAndCheckSMS(long long cmsId, int R, int C, const char basinGrid[][MAX_COLS],
                      int &smsLen, int &smsCount, long long &smsHash, bool &isOk);
void showPart6(long long cmsId, int N, int R, int C, const char firstChar[],
               const char secondChar[], const int codeNum[], const int locRow[],
               const int locCol[], const long long mDemand[], const int cellKind[][MAX_COLS],
               const char basinGrid[][MAX_COLS], int basinTotal,
               const long long basinLitres[], long long &p6Sig);
void searchMohallaCode(int N, const char firstChar[], const char secondChar[],
                       const int codeNum[], const char mType[], const int mSize[],
                       const long long mDemand[], const int locRow[], const int locCol[],
                       const char queryCode[]);
bool runSingleCmd(int cmdId, char tokens[][MAX_TEXT], int tokenCnt, bool &idReady,
                  long long &cmsId, long long &rngState, int &N, int &PCT, int &VAR,
                  int &M, int &Q, int &R, int &C, int &SM, int &DIR, int &KW, int &KB,
                  int &NR, int &K, char mType[], int mSize[], long long mDemand[],
                  char firstChar[], char secondChar[], int codeNum[], int locRow[],
                  int locCol[], long long &totalDemand, int heightGrid[][MAX_COLS],
                  int cellKind[][MAX_COLS], int rainGrid[][MAX_COLS],
                  char basinGrid[][MAX_COLS], int sinkRows[], int sinkCols[],
                  int basinCells[], long long basinLitres[], int &basinTotal, long long sigArr[]);

// ==================== PART 0 ====================

// Appends itemVal into running signature sigVal modulo 1000000007.
// Inputs: sigVal (by ref), itemVal. Output: updates sigVal.
void appendSig(long long &sigVal, long long itemVal) {
    sigVal = (sigVal * 31 + itemVal) % SIG_MOD;
}

// Computes all 13 individual parameters from cmsId via reference parameters.
// Inputs: cmsId. Outputs: N, PCT, VAR, M, Q, R, C, SM, DIR, KW, KB, NR, K (by ref).
void computeAllParams(long long cmsId, int &N, int &PCT, int &VAR, int &M, int &Q,
                      int &R, int &C, int &SM, int &DIR, int &KW, int &KB, int &NR, int &K) {
    N   = 12 + (int)(cmsId % 7);
    PCT = 40 + (int)(cmsId % 31);
    VAR = (int)(cmsId % 2);
    M   = 10 + (int)(cmsId % 6);
    Q   = 12000 + 500 * (int)(cmsId % 13);
    R   = 12 + (int)(cmsId % 5);
    C   = 16 + (int)((cmsId / 10) % 7);
    SM  = 5 + (int)((cmsId / 100) % 3);
    DIR = (int)(cmsId % 8);
    KW  = 2 + (int)((cmsId / 1000) % 3);
    KB  = 3 + (int)((cmsId / 10000) % 4);
    NR  = 6 + (int)((cmsId / 7) % 3);
    K   = 20 + (int)(cmsId % 11);
}

// Prints all 13 parameters and computes P0 SIGNATURE.
// Inputs: all 13 parameters. Output: prints Part 0 and sets p0Sig (by ref).
void showPart0(int N, int PCT, int VAR, int M, int Q, int R, int C,
               int SM, int DIR, int KW, int KB, int NR, int K, long long &p0Sig) {
    int vals[13] = {N, PCT, VAR, M, Q, R, C, SM, DIR, KW, KB, NR, K};
    cout << "------Parameters------\n";
    cout << "No. of mohallas (N) : " << N << "\n";
    cout << "Percent of demand available (PCT) : " << PCT << "\n";
    cout << "Rule inside Policy A (VAR) : " << VAR << "\n";
    cout << "Number of tanker requests (M) : " << M << "\n";
    cout << "Tanker capacity in Liters (Q) : " << Q << "\n";
    cout << "Rows of the Map (R) : " << R << "\n";
    cout << "Columns of the Map (C) : " << C << "\n";
    cout << "Smoothing rounds (SM) : " << SM << "\n";
    cout << "Direction Order (DIR) : " << DIR << "\n";
    cout << "Number of Wells (KW) : " << KW << "\n";
    cout << "Number of rock cells (KB) : " << KB << "\n";
    cout << "Number of reservoirs (NR) : " << NR << "\n";
    cout << "Walk Length (K) : " << K << "\n";
    p0Sig = 0;
    for (int i = 0; i < 13; i++) appendSig(p0Sig, vals[i]);
    cout << "P0 SIGNATURE = " << p0Sig << "\n\n";
}

// Advances the Park-Miller LCG state and returns the updated value.
// Input: rngState (by ref). Output: updated random state.
long long nextRand(long long &rngState) {
    rngState = (rngState * 48271) % 2147483647;
    return rngState;
}

// Returns a pseudo-random integer between lowVal and highVal inclusive.
// Inputs: rngState (by ref), lowVal, highVal. Output: random integer.
long long randRange(long long &rngState, int lowVal, int highVal) {
    return lowVal + nextRand(rngState) % (highVal - lowVal + 1);
}

// Initializes rngState for partNum and performs 10 warm-up calls.
// Inputs: rngState (by ref), cmsId, partNum. Output: updates rngState.
void initPartRng(long long &rngState, long long cmsId, int partNum) {
    rngState = cmsId * 10 + partNum;
    for (int i = 1; i <= 10; i++) nextRand(rngState);
}

// ==================== PART 1 ====================

// Checks whether (ch1, ch2, numVal) matches any earlier mohalla 0..limit-1.
// Inputs: code arrays, candidate values, limit. Output: true if duplicate.
bool hasSameCode(const char firstChar[], const char secondChar[], const int codeNum[],
                 char ch1, char ch2, int numVal, int limit) {
    for (int j = 0; j < limit; j++) {
        if (firstChar[j] == ch1 && secondChar[j] == ch2 && codeNum[j] == numVal) return true;
    }
    return false;
}

// Generates N mohallas using Part 1 RNG order and computes totalDemand.
// Inputs: rngState (by ref), cmsId, N. Outputs: mohalla arrays and totalDemand (by ref).
void buildMohallas(long long &rngState, long long cmsId, int N, char mType[],
                   int mSize[], long long mDemand[], char firstChar[], char secondChar[],
                   int codeNum[], int locRow[], int locCol[], long long &totalDemand) {
    initPartRng(rngState, cmsId, 1);
    totalDemand = 0;
    for (int i = 0; i < N; i++) {
        long long draw = randRange(rngState, 1, 100);
        int lowSz, highSz, litresPerUnit;
        if (draw <= 8)       { mType[i] = 'H'; lowSz = 50;  highSz = 400;  litresPerUnit = 120; }
        else if (draw <= 20) { mType[i] = 'S'; lowSz = 200; highSz = 1500; litresPerUnit = 20; }
        else if (draw <= 40) { mType[i] = 'F'; lowSz = 5;   highSz = 60;   litresPerUnit = 3000; }
        else                 { mType[i] = 'R'; lowSz = 300; highSz = 6000; litresPerUnit = 75; }
        mSize[i] = (int)randRange(rngState, lowSz, highSz);
        char ch1, ch2; int numVal;
        do {
            ch1 = 'A' + (int)randRange(rngState, 0, 25);
            ch2 = 'A' + (int)randRange(rngState, 0, 25);
            numVal = (int)randRange(rngState, 100, 999);
        } while (hasSameCode(firstChar, secondChar, codeNum, ch1, ch2, numVal, i));
        firstChar[i] = ch1; secondChar[i] = ch2; codeNum[i] = numVal;
        locRow[i] = (int)randRange(rngState, 0, 99);
        locCol[i] = (int)randRange(rngState, 0, 99);
        mDemand[i] = (long long)mSize[i] * litresPerUnit;
        totalDemand += mDemand[i];
    }
}

// Prints mohalla table, H/S/R/F totals, totalDemand, and P1 SIGNATURE.
// Inputs: N, mohalla arrays, totalDemand. Output: sets p1Sig (by ref).
void showPart1(int N, const char mType[], const int mSize[], const long long mDemand[],
               const char firstChar[], const char secondChar[], const int codeNum[],
               const int locRow[], const int locCol[], long long totalDemand, long long &p1Sig) {
    p1Sig = 0;
    for (int i = 0; i < N; i++) {
        cout << (i + 1) << ". " << firstChar[i] << secondChar[i] << "-" << codeNum[i]
             << " " << mType[i] << " " << mSize[i] << " " << mDemand[i]
             << " (" << locRow[i] << "," << locCol[i] << ")\n";
        int typeId = (mType[i] == 'H') ? 1 : (mType[i] == 'S') ? 2 : (mType[i] == 'R') ? 3 : 4;
        appendSig(p1Sig, typeId); appendSig(p1Sig, mSize[i]);
        appendSig(p1Sig, (int)firstChar[i]); appendSig(p1Sig, (int)secondChar[i]);
        appendSig(p1Sig, (int)'-');
        appendSig(p1Sig, '0' + (codeNum[i] / 100));
        appendSig(p1Sig, '0' + (codeNum[i] / 10) % 10);
        appendSig(p1Sig, '0' + (codeNum[i] % 10));
        appendSig(p1Sig, locRow[i]); appendSig(p1Sig, locCol[i]);
        appendSig(p1Sig, mDemand[i]);
    }
    appendSig(p1Sig, totalDemand);
    char typeOrder[4] = {'H', 'S', 'R', 'F'};
    for (int j = 0; j < 4; j++) {
        long long typeSum = 0; int typeCnt = 0;
        for (int k = 0; k < N; k++) {
            if (mType[k] == typeOrder[j]) { typeSum += mDemand[k]; typeCnt++; }
        }
        cout << typeOrder[j] << ": " << typeCnt << " mohallas, demand = " << typeSum << "\n";
    }
    cout << "Total Demand D = " << totalDemand << "\nP1 SIGNATURE = " << p1Sig << "\n\n";
}

// ==================== PART 2 ====================

// Maps mohalla type character to Policy A rank (H=1, S=2, R=3, F=4).
// Input: tChar. Output: rank 1..4.
int getTypeRank(char tChar) {
    if (tChar == 'H') return 1;
    if (tChar == 'S') return 2;
    if (tChar == 'R') return 3;
    return 4;
}

// Returns true if mohalla idxA precedes idxB under Policy A rules.
// Inputs: idxA, idxB, mType[], mDemand[], VAR. Output: bool.
bool checkOrderA(int idxA, int idxB, const char mType[], const long long mDemand[], int VAR) {
    int rankA = getTypeRank(mType[idxA]), rankB = getTypeRank(mType[idxB]);
    if (rankA != rankB) return rankA < rankB;
    if (mDemand[idxA] != mDemand[idxB]) {
        if (VAR == 0) return mDemand[idxA] < mDemand[idxB];
        return mDemand[idxA] > mDemand[idxB];
    }
    return idxA < idxB;
}

// Computes Policy A serving order serveOrder[] and allocation giveA[].
// Inputs: N, VAR, availWater, mType[], mDemand[]. Outputs: serveOrder[], giveA[].
void policyA(int N, int VAR, long long availWater, const char mType[],
             const long long mDemand[], int serveOrder[], long long giveA[]) {
    for (int i = 0; i < N; i++) serveOrder[i] = i;
    for (int i = 0; i < N - 1; i++) {
        for (int j = 0; j < N - 1 - i; j++) {
            if (checkOrderA(serveOrder[j + 1], serveOrder[j], mType, mDemand, VAR)) {
                int swapVal = serveOrder[j]; serveOrder[j] = serveOrder[j + 1]; serveOrder[j + 1] = swapVal;
            }
        }
    }
    long long waterLeft = availWater;
    for (int i = 0; i < N; i++) {
        int idx = serveOrder[i];
        if (waterLeft >= mDemand[idx]) { giveA[idx] = mDemand[idx]; waterLeft -= mDemand[idx]; }
        else { giveA[idx] = waterLeft; waterLeft = 0; }
    }
}

// Distributes availWater proportionally among itemCount items via Largest Remainder.
// Inputs: itemCount, availWater, totalDem, itemDemand[]. Output: fills giveB[].
void policyB(int itemCount, long long availWater, long long totalDem,
             const long long itemDemand[], long long giveB[]) {
    long long remArr[20], baseSum = 0;
    int rankIdx[20];
    for (int i = 0; i < itemCount; i++) {
        giveB[i] = (totalDem > 0) ? (availWater * itemDemand[i]) / totalDem : 0;
        remArr[i] = (totalDem > 0) ? (availWater * itemDemand[i]) % totalDem : 0;
        baseSum += giveB[i]; rankIdx[i] = i;
    }
    long long extraLitres = availWater - baseSum;
    for (int i = 0; i < itemCount - 1; i++) {
        for (int j = 0; j < itemCount - 1 - i; j++) {
            int posA = rankIdx[j], posB = rankIdx[j + 1];
            if (remArr[posB] > remArr[posA] || (remArr[posB] == remArr[posA] && posB < posA)) {
                rankIdx[j] = posB; rankIdx[j + 1] = posA;
            }
        }
    }
    for (int i = 0; i < extraLitres; i++) giveB[rankIdx[i]] += 1;
}

// Policy C: Hospitals get 100% first; remaining water uses Policy B on S/R/F.
// Inputs: N, availWater, mType[], mDemand[]. Output: fills giveC[].
void policyC(int N, long long availWater, const char mType[],
             const long long mDemand[], long long giveC[]) {
    long long waterLeft = availWater, otherDem = 0, subDem[20], subGive[20];
    int origIdx[20], otherCnt = 0;
    for (int i = 0; i < N; i++) {
        if (mType[i] == 'H') {
            long long give = (waterLeft >= mDemand[i]) ? mDemand[i] : waterLeft;
            giveC[i] = give; waterLeft -= give;
        } else {
            giveC[i] = 0; subDem[otherCnt] = mDemand[i]; origIdx[otherCnt++] = i; otherDem += mDemand[i];
        }
    }
    if (otherCnt > 0 && otherDem > 0 && waterLeft > 0) {
        policyB(otherCnt, waterLeft, otherDem, subDem, subGive);
        for (int i = 0; i < otherCnt; i++) giveC[origIdx[i]] = subGive[i];
    }
}

// Computes FULL, ZERO, MIN%, and AVG% measures for one policy allocation.
// Inputs: N, mDemand[], giveArr[]. Outputs: fullCnt, zeroCnt, minPct, avgPct (by ref).
void calcPolicyStats(int N, const long long mDemand[], const long long giveArr[],
                     int &fullCnt, int &zeroCnt, int &minPct, int &avgPct) {
    fullCnt = 0; zeroCnt = 0; minPct = 100;
    long long pctSum = 0;
    for (int i = 0; i < N; i++) {
        if (giveArr[i] == mDemand[i]) fullCnt++;
        if (giveArr[i] == 0) zeroCnt++;
        int pct = (int)((giveArr[i] * 100) / mDemand[i]);
        if (pct < minPct) minPct = pct;
        pctSum += pct;
    }
    avgPct = (int)(pctSum / N);
}

// Copies mDemand[] into sortedDem[] and sorts ascending.
// Inputs: N, mDemand[]. Output: sortedDem[].
void sortDemandCopy(int N, const long long mDemand[], long long sortedDem[]) {
    for (int i = 0; i < N; i++) sortedDem[i] = mDemand[i];
    for (int i = 0; i < N - 1; i++) {
        for (int j = 0; j < N - 1 - i; j++) {
            if (sortedDem[j] > sortedDem[j + 1]) {
                long long swapVal = sortedDem[j]; sortedDem[j] = sortedDem[j + 1]; sortedDem[j + 1] = swapVal;
            }
        }
    }
}

// Counts demands <= targetX using binary search and records comparisons.
// Inputs: N, sortedDem[], targetX. Output: count <= targetX and cmpCnt (by ref).
int binSearchCount(int N, const long long sortedDem[], long long targetX, int &cmpCnt) {
    cmpCnt = 0;
    int low = 0, high = N;
    while (low < high) {
        int mid = (low + high) / 2;
        cmpCnt++;
        if (sortedDem[mid] <= targetX) low = mid + 1;
        else high = mid;
    }
    return low;
}

// Counts demands <= targetX using linear search and records comparisons.
// Inputs: N, sortedDem[], targetX. Output: count <= targetX and cmpCnt (by ref).
int linSearchCount(int N, const long long sortedDem[], long long targetX, int &cmpCnt) {
    cmpCnt = 0;
    int pos = 0;
    while (pos < N) {
        cmpCnt++;
        if (sortedDem[pos] > targetX) break;
        pos = pos + 1;
    }
    return pos;
}

// Runs binary and linear search checks for X1, X2, X3 and updates p2Sig.
// Inputs: N, availWater, mDemand[], p2Sig (by ref). Output: prints search counts.
void runSearchChecks(int N, long long availWater, const long long mDemand[], long long &p2Sig) {
    long long sortedDem[20], targets[3] = {availWater / N, 50000, 250000};
    sortDemandCopy(N, mDemand, sortedDem);
    for (int k = 0; k < 3; k++) {
        int bCmp = 0, lCmp = 0;
        int bAns = binSearchCount(N, sortedDem, targets[k], bCmp);
        int lAns = linSearchCount(N, sortedDem, targets[k], lCmp);
        cout << "X = " << targets[k] << ": binary ans=" << bAns << " (cmp=" << bCmp
             << "), linear ans=" << lAns << " (cmp=" << lCmp << ")\n";
        appendSig(p2Sig, targets[k]); appendSig(p2Sig, bAns);
        appendSig(p2Sig, bCmp); appendSig(p2Sig, lCmp);
    }
}

// Runs Policies A, B, C, prints Part 2 output, and computes P2 SIGNATURE.
// Inputs: N, PCT, VAR, totalDemand, mType[], mDemand[]. Output: sets p2Sig (by ref).
void showPart2(int N, int PCT, int VAR, long long totalDemand, const char mType[],
               const long long mDemand[], long long &p2Sig) {
    long long availWater = (totalDemand * PCT) / 100, giveA[20], giveB[20], giveC[20];
    int serveOrder[20];
    policyA(N, VAR, availWater, mType, mDemand, serveOrder, giveA);
    policyB(N, availWater, totalDemand, mDemand, giveB);
    policyC(N, availWater, mType, mDemand, giveC);
    cout << "\n--- Part 2: Sharing the Water ---\nV = " << availWater << "\nPolicy A order:";
    for (int i = 0; i < N; i++) cout << " " << (serveOrder[i] + 1);
    cout << "\n#   Demand    PolicyA   PolicyB   PolicyC\n";
    for (int i = 0; i < N; i++) {
        cout << (i + 1) << "   " << mDemand[i] << "   " << giveA[i]
             << "   " << giveB[i] << "   " << giveC[i] << "\n";
    }
    int fA, zA, mA, aA, fB, zB, mB, aB, fC, zC, mC, aC;
    calcPolicyStats(N, mDemand, giveA, fA, zA, mA, aA);
    calcPolicyStats(N, mDemand, giveB, fB, zB, mB, aB);
    calcPolicyStats(N, mDemand, giveC, fC, zC, mC, aC);
    cout << "A: FULL " << fA << ", ZERO " << zA << ", MIN% " << mA << ", AVG% " << aA << "\n";
    cout << "B: FULL " << fB << ", ZERO " << zB << ", MIN% " << mB << ", AVG% " << aB << "\n";
    cout << "C: FULL " << fC << ", ZERO " << zC << ", MIN% " << mC << ", AVG% " << aC << "\n";
    p2Sig = 0; appendSig(p2Sig, availWater);
    for (int i = 0; i < N; i++) appendSig(p2Sig, giveA[i]);
    for (int i = 0; i < N; i++) appendSig(p2Sig, giveB[i]);
    appendSig(p2Sig, fA); appendSig(p2Sig, zA); appendSig(p2Sig, mA); appendSig(p2Sig, aA);
    appendSig(p2Sig, fB); appendSig(p2Sig, zB); appendSig(p2Sig, mB); appendSig(p2Sig, aB);
    runSearchChecks(N, availWater, mDemand, p2Sig);
    cout << "P2 SIGNATURE = " << p2Sig << "\n\n";
}

// ==================== PART 3 ====================

// Recursive tanker loader for Versions 1, 2, and 3 (TAKE first, then SKIP).
// Inputs: version, pos, limit, cap, reqLitres[], reqPri[], suffixPri[], usedL, usedP. Outputs: bestPri, bestLitres, bestChosen[], callCnt.
void searchTanker(int version, int pos, int limit, int cap, const int reqLitres[],
                  const int reqPri[], const int suffixPri[], int usedL, int usedP,
                  int curChosen[], int &bestPri, int &bestLitres,
                  int bestChosen[], long long &callCnt) {
    callCnt++;
    if (version == 3 && usedP + suffixPri[pos] < bestPri) return;
    if (pos == limit) {
        if (usedL <= cap && (usedP > bestPri || (usedP == bestPri && usedL < bestLitres))) {
            bestPri = usedP; bestLitres = usedL;
            for (int i = 0; i < limit; i++) bestChosen[i] = curChosen[i];
        }
        return;
    }
    if (version == 1 || usedL + reqLitres[pos] <= cap) {
        curChosen[pos] = 1;
        searchTanker(version, pos + 1, limit, cap, reqLitres, reqPri, suffixPri,
                     usedL + reqLitres[pos], usedP + reqPri[pos],
                     curChosen, bestPri, bestLitres, bestChosen, callCnt);
    }
    curChosen[pos] = 0;
    searchTanker(version, pos + 1, limit, cap, reqLitres, reqPri, suffixPri,
                 usedL, usedP, curChosen, bestPri, bestLitres, bestChosen, callCnt);
}

// Generates M requests, runs tanker Versions 1-3 + small test, and computes P3 SIGNATURE.
// Inputs: rngState (by ref), cmsId, M, Q. Output: prints Part 3 and sets p3Sig (by ref).
void showPart3(long long &rngState, long long cmsId, int M, int Q, long long &p3Sig) {
    int reqLitres[20], reqPri[20], suffixPri[21], cur[20], pk1[20], pk2[20], pk3[20], pk4[20];
    initPartRng(rngState, cmsId, 3);
    for (int j = 0; j < M; j++) {
        reqLitres[j] = (int)randRange(rngState, 10, 90) * 100;
        reqPri[j] = (int)randRange(rngState, 1, 9);
        pk1[j] = 0; pk2[j] = 0; pk3[j] = 0;
    }
    suffixPri[M] = 0;
    for (int i = M - 1; i >= 0; i--) suffixPri[i] = suffixPri[i + 1] + reqPri[i];
    int bP1 = 0, bL1 = 0, bP2 = 0, bL2 = 0, bP3 = 0, bL3 = 0, bP4 = 0, bL4 = 0;
    long long c1 = 0, c2 = 0, c3 = 0, c4 = 0;
    searchTanker(1, 0, M, Q, reqLitres, reqPri, suffixPri, 0, 0, cur, bP1, bL1, pk1, c1);
    searchTanker(2, 0, M, Q, reqLitres, reqPri, suffixPri, 0, 0, cur, bP2, bL2, pk2, c2);
    searchTanker(3, 0, M, Q, reqLitres, reqPri, suffixPri, 0, 0, cur, bP3, bL3, pk3, c3);
    int capQ4 = (reqLitres[0] + reqLitres[1] + reqLitres[2] + reqLitres[3]) / 2;
    for (int i = 0; i < 4; i++) pk4[i] = 0;
    searchTanker(2, 0, 4, capQ4, reqLitres, reqPri, suffixPri, 0, 0, cur, bP4, bL4, pk4, c4);
    cout << "--- Part 3: The Emergency Tanker ---\n";
    for (int i = 0; i < M; i++) cout << "Request " << (i + 1) << ": " << reqLitres[i] << " L, priority " << reqPri[i] << "\n";
    cout << "Best group:"; for (int i = 0; i < M; i++) if (pk1[i]) cout << " " << (i + 1);
    cout << " (" << bL1 << " L, priority " << bP1 << ")\nCalls: V1=" << c1 << ", V2=" << c2 << ", V3=" << c3 << "\n";
    bool allSame = true;
    for (int i = 0; i < M; i++) if (pk1[i] != pk2[i] || pk1[i] != pk3[i]) allSame = false;
    cout << "SAME ANSWER IN ALL VERSIONS: " << (allSame ? "YES" : "NO") << "\nSmall test Q4=" << capQ4 << ":";
    for (int i = 0; i < 4; i++) if (pk4[i]) cout << " " << (i + 1);
    cout << " (" << bL4 << " L, priority " << bP4 << "), calls=" << c4 << "\n";
    p3Sig = 0;
    for (int i = 0; i < M; i++) { appendSig(p3Sig, reqLitres[i]); appendSig(p3Sig, reqPri[i]); }
    for (int i = 0; i < M; i++) if (pk1[i]) appendSig(p3Sig, i + 1);
    appendSig(p3Sig, bP1); appendSig(p3Sig, bL1);
    appendSig(p3Sig, c1); appendSig(p3Sig, c2); appendSig(p3Sig, c3);
    appendSig(p3Sig, capQ4);
    for (int i = 0; i < 4; i++) if (pk4[i]) appendSig(p3Sig, i + 1);
    appendSig(p3Sig, bP4); appendSig(p3Sig, bL4); appendSig(p3Sig, c4);
    cout << "P3 SIGNATURE = " << p3Sig << "\n\n";
}

// ==================== PART 4 ====================

// Returns the absolute value of val without using <cmath>.
// Input: val. Output: |val|.
int intAbs(int val) { return (val < 0) ? -val : val; }

// Fills dRow[0..3] and dCol[0..3] for direction order DIR (0..7).
// Input: DIR. Outputs: dRow[], dCol[].
void loadDirSteps(int DIR, int dRow[], int dCol[]) {
    const char dirTable[8][5] = {"NESW","ESWN","SWNE","WNES","NWSE","WSEN","SENW","ENWS"};
    for (int k = 0; k < 4; k++) {
        char step = dirTable[DIR][k];
        if (step == 'N')      { dRow[k] = -1; dCol[k] = 0; }
        else if (step == 'E') { dRow[k] = 0;  dCol[k] = 1; }
        else if (step == 'S') { dRow[k] = 1;  dCol[k] = 0; }
        else                  { dRow[k] = 0;  dCol[k] = -1; }
    }
}

// Builds heights, smooths SM times, adds valley shape, wells, rocks, and rain.
// Inputs: rngState (by ref), cmsId, R, C, SM, KW, KB. Outputs: heightGrid, cellKind, rainGrid.
void createValleyGrid(long long &rngState, long long cmsId, int R, int C, int SM,
                      int KW, int KB, int heightGrid[][MAX_COLS],
                      int cellKind[][MAX_COLS], int rainGrid[][MAX_COLS]) {
    int tempGrid[MAX_ROWS][MAX_COLS];
    initPartRng(rngState, cmsId, 4);
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) { heightGrid[i][j] = (int)randRange(rngState, 0, 499); cellKind[i][j] = 0; }
    for (int rd = 0; rd < SM; rd++) {
        for (int i = 0; i < R; i++) {
            for (int j = 0; j < C; j++) {
                int sum = heightGrid[i][j], cnt = 1;
                if (i > 0)     { sum += heightGrid[i - 1][j]; cnt++; }
                if (i + 1 < R) { sum += heightGrid[i + 1][j]; cnt++; }
                if (j > 0)     { sum += heightGrid[i][j - 1]; cnt++; }
                if (j + 1 < C) { sum += heightGrid[i][j + 1]; cnt++; }
                tempGrid[i][j] = sum / cnt;
            }
        }
        for (int i = 0; i < R; i++)
            for (int j = 0; j < C; j++) heightGrid[i][j] = tempGrid[i][j];
    }
    int centerR = (int)randRange(rngState, 0, R - 1), centerC = (int)randRange(rngState, 0, C - 1);
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) heightGrid[i][j] += 12 * (intAbs(i - centerR) + intAbs(j - centerC));
    for (int w = 0; w < KW; w++) {
        int rr, cc;
        do { rr = (int)randRange(rngState, 0, R - 1); cc = (int)randRange(rngState, 0, C - 1); } while (cellKind[rr][cc] != 0);
        cellKind[rr][cc] = 1;
    }
    for (int b = 0; b < KB; b++) {
        int rr, cc;
        do { rr = (int)randRange(rngState, 0, R - 1); cc = (int)randRange(rngState, 0, C - 1); } while (cellKind[rr][cc] != 0);
        cellKind[rr][cc] = 2;
    }
    int stormR = (int)randRange(rngState, 0, R - 1), stormC = (int)randRange(rngState, 0, C - 1);
    int peakRain = (int)randRange(rngState, 60, 120);
    for (int i = 0; i < R; i++) {
        for (int j = 0; j < C; j++) {
            int rainVal = peakRain - 6 * (intAbs(i - stormR) + intAbs(j - stormC));
            rainGrid[i][j] = (rainVal < 0 || cellKind[i][j] == 2) ? 0 : rainVal;
        }
    }
}

// Recursively finds the sink of (row, col) using memoization arrays memoRow and memoCol.
// Inputs: row, col, R, C, DIR, heightGrid, cellKind, memoRow, memoCol. Outputs: sinkRow, sinkCol, callCnt.
void traceSinkMemo(int row, int col, int R, int C, int DIR, const int heightGrid[][MAX_COLS],
                   const int cellKind[][MAX_COLS], int memoRow[][MAX_COLS],
                   int memoCol[][MAX_COLS], int &sinkRow, int &sinkCol, long long &callCnt) {
    callCnt++;
    if (memoRow[row][col] != -1) { sinkRow = memoRow[row][col]; sinkCol = memoCol[row][col]; return; }
    if (cellKind[row][col] == 1) { sinkRow = row; sinkCol = col; memoRow[row][col] = row; memoCol[row][col] = col; return; }
    int dRow[4], dCol[4]; loadDirSteps(DIR, dRow, dCol);
    int bestR = -1, bestC = -1, lowestH = heightGrid[row][col];
    for (int k = 0; k < 4; k++) {
        int nr = row + dRow[k], nc = col + dCol[k];
        if (nr >= 0 && nr < R && nc >= 0 && nc < C && cellKind[nr][nc] != 2 && heightGrid[nr][nc] < lowestH) {
            lowestH = heightGrid[nr][nc]; bestR = nr; bestC = nc;
        }
    }
    if (bestR == -1) { sinkRow = row; sinkCol = col; }
    else traceSinkMemo(bestR, bestC, R, C, DIR, heightGrid, cellKind, memoRow, memoCol, sinkRow, sinkCol, callCnt);
    memoRow[row][col] = sinkRow; memoCol[row][col] = sinkCol;
}

// Recursively finds the sink of (row, col) without memoization.
// Inputs: row, col, R, C, DIR, heightGrid, cellKind. Outputs: sinkRow, sinkCol, callCnt.
void traceSinkPlain(int row, int col, int R, int C, int DIR, const int heightGrid[][MAX_COLS],
                    const int cellKind[][MAX_COLS], int &sinkRow, int &sinkCol, long long &callCnt) {
    callCnt++;
    if (cellKind[row][col] == 1) { sinkRow = row; sinkCol = col; return; }
    int dRow[4], dCol[4]; loadDirSteps(DIR, dRow, dCol);
    int bestR = -1, bestC = -1, lowestH = heightGrid[row][col];
    for (int k = 0; k < 4; k++) {
        int nr = row + dRow[k], nc = col + dCol[k];
        if (nr >= 0 && nr < R && nc >= 0 && nc < C && cellKind[nr][nc] != 2 && heightGrid[nr][nc] < lowestH) {
            lowestH = heightGrid[nr][nc]; bestR = nr; bestC = nc;
        }
    }
    if (bestR == -1) { sinkRow = row; sinkCol = col; }
    else traceSinkPlain(bestR, bestC, R, C, DIR, heightGrid, cellKind, sinkRow, sinkCol, callCnt);
}

// Computes basins, sorts sinks, and assigns A..Z/a..z labels and water totals.
// Inputs: R, C, DIR, heightGrid, cellKind, rainGrid. Outputs: basinGrid, basin arrays, calls.
void buildBasins(int R, int C, int DIR, const int heightGrid[][MAX_COLS],
                 const int cellKind[][MAX_COLS], const int rainGrid[][MAX_COLS],
                 char basinGrid[][MAX_COLS], int sinkRows[], int sinkCols[],
                 int basinCells[], long long basinLitres[], int &basinTotal,
                 long long &memoCalls, long long &plainCalls) {
    int memoR[MAX_ROWS][MAX_COLS], memoC[MAX_ROWS][MAX_COLS], sR[MAX_ROWS][MAX_COLS], sC[MAX_ROWS][MAX_COLS];
    for (int i = 0; i < R; i++) for (int j = 0; j < C; j++) { memoR[i][j] = -1; memoC[i][j] = -1; }
    memoCalls = 0; plainCalls = 0; basinTotal = 0;
    for (int i = 0; i < R; i++) for (int j = 0; j < C; j++) {
        if (cellKind[i][j] == 2) continue;
        traceSinkMemo(i, j, R, C, DIR, heightGrid, cellKind, memoR, memoC, sR[i][j], sC[i][j], memoCalls);
        int tr, tc; traceSinkPlain(i, j, R, C, DIR, heightGrid, cellKind, tr, tc, plainCalls);
        if (sR[i][j] == i && sC[i][j] == j) {
            sinkRows[basinTotal] = i; sinkCols[basinTotal] = j; basinCells[basinTotal] = 0; basinLitres[basinTotal++] = 0;
        }
    }
    for (int i = 0; i < basinTotal - 1; i++) for (int j = 0; j < basinTotal - 1 - i; j++) {
        int r1 = sinkRows[j], c1 = sinkCols[j], r2 = sinkRows[j + 1], c2 = sinkCols[j + 1];
        if (heightGrid[r2][c2] < heightGrid[r1][c1] || (heightGrid[r2][c2] == heightGrid[r1][c1] && (r2 < r1 || (r2 == r1 && c2 < c1)))) {
            sinkRows[j] = r2; sinkCols[j] = c2; sinkRows[j + 1] = r1; sinkCols[j + 1] = c1;
        }
    }
    for (int i = 0; i < R; i++) for (int j = 0; j < C; j++) {
        if (cellKind[i][j] == 2) { basinGrid[i][j] = '#'; continue; }
        for (int b = 0; b < basinTotal; b++) if (sR[i][j] == sinkRows[b] && sC[i][j] == sinkCols[b]) {
            basinGrid[i][j] = (b < 26) ? ('A' + b) : ('a' + b - 26);
            basinCells[b]++; basinLitres[b] += (long long)rainGrid[i][j] * 200; break;
        }
    }
}

// Prints the flow map, basin map, basin summary table, and call counts.
// Inputs: R, C, DIR, heightGrid, cellKind, basinGrid, basin arrays, basinTotal, calls. Output: prints Part 4 maps/table.
void displayBasinMaps(int R, int C, int DIR, const int heightGrid[][MAX_COLS],
                      const int cellKind[][MAX_COLS], const char basinGrid[][MAX_COLS],
                      const int sinkRows[], const int sinkCols[], const int basinCells[],
                      const long long basinLitres[], int basinTotal,
                      long long memoCalls, long long plainCalls) {
    int dRow[4], dCol[4]; loadDirSteps(DIR, dRow, dCol);
    cout << "Flow Map:\n";
    for (int i = 0; i < R; i++) {
        for (int j = 0; j < C; j++) {
            char sym = (cellKind[i][j] == 2) ? '#' : (cellKind[i][j] == 1) ? 'W' : 'o';
            if (cellKind[i][j] == 0) {
                int br = -1, bc = -1, bh = heightGrid[i][j];
                for (int k = 0; k < 4; k++) {
                    int nr = i + dRow[k], nc = j + dCol[k];
                    if (nr >= 0 && nr < R && nc >= 0 && nc < C && cellKind[nr][nc] != 2 && heightGrid[nr][nc] < bh) {
                        bh = heightGrid[nr][nc]; br = nr; bc = nc;
                    }
                }
                if (br != -1) sym = (br < i) ? '^' : (br > i) ? 'v' : (bc > j) ? '>' : '<';
            }
            cout << sym << " ";
        }
        cout << "\n";
    }
    cout << "Basin Map:\n";
    for (int i = 0; i < R; i++) { for (int j = 0; j < C; j++) cout << basinGrid[i][j] << " "; cout << "\n"; }
    for (int b = 0; b < basinTotal; b++) {
        char bLabel = (b < 26) ? ('A' + b) : ('a' + b - 26);
        cout << "Basin " << bLabel << ": sink (" << sinkRows[b] << "," << sinkCols[b] << "), h=" << heightGrid[sinkRows[b]][sinkCols[b]]
             << ", " << ((cellKind[sinkRows[b]][sinkCols[b]] == 1) ? "WELL" : "NATURAL")
             << ", cells=" << basinCells[b] << ", water=" << basinLitres[b] << "\n";
    }
    cout << "Calls: with memory = " << memoCalls << ", without memory = " << plainCalls << "\n";
}

// Builds and displays Part 4 valley map, basins, and P4 SIGNATURE.
// Inputs: rngState, cmsId, R, C, SM, DIR, KW, KB. Outputs: grids, basin arrays, p4Sig (by ref).
void showPart4(long long &rngState, long long cmsId, int R, int C, int SM, int DIR,
               int KW, int KB, int heightGrid[][MAX_COLS], int cellKind[][MAX_COLS],
               int rainGrid[][MAX_COLS], char basinGrid[][MAX_COLS], int sinkRows[],
               int sinkCols[], int basinCells[], long long basinLitres[],
               int &basinTotal, long long &p4Sig) {
    long long memoCalls = 0, plainCalls = 0;
    createValleyGrid(rngState, cmsId, R, C, SM, KW, KB, heightGrid, cellKind, rainGrid);
    cout << "--- Part 4: Map the Valley ---\nHeight Map:\n";
    for (int i = 0; i < R; i++) { for (int j = 0; j < C; j++) cout << setw(4) << heightGrid[i][j]; cout << "\n"; }
    buildBasins(R, C, DIR, heightGrid, cellKind, rainGrid, basinGrid, sinkRows, sinkCols,
                basinCells, basinLitres, basinTotal, memoCalls, plainCalls);
    displayBasinMaps(R, C, DIR, heightGrid, cellKind, basinGrid, sinkRows, sinkCols,
                     basinCells, basinLitres, basinTotal, memoCalls, plainCalls);
    p4Sig = 0;
    for (int i = 0; i < R; i++) for (int j = 0; j < C; j++) appendSig(p4Sig, heightGrid[i][j]);
    for (int i = 0; i < R; i++) for (int j = 0; j < C; j++) appendSig(p4Sig, (int)basinGrid[i][j]);
    for (int b = 0; b < basinTotal; b++) {
        appendSig(p4Sig, sinkRows[b]); appendSig(p4Sig, sinkCols[b]);
        appendSig(p4Sig, basinCells[b]); appendSig(p4Sig, basinLitres[b]);
    }
    appendSig(p4Sig, memoCalls); appendSig(p4Sig, plainCalls);
    cout << "P4 SIGNATURE = " << p4Sig << "\n\n";
}

// Reads a custom R x C height map from cin and prints flow/basin analysis.
// Inputs: R, C, DIR. Output: prints flow map, basin map, table, and calls.
void testCustomMap(int R, int C, int DIR) {
    int hGrid[MAX_ROWS][MAX_COLS], cKind[MAX_ROWS][MAX_COLS], rGrid[MAX_ROWS][MAX_COLS], sR[60], sC[60], bCells[60], bTot = 0;
    char bGrid[MAX_ROWS][MAX_COLS]; long long bWater[60], cM = 0, cP = 0;
    for (int i = 0; i < R; i++) for (int j = 0; j < C; j++) { cin >> hGrid[i][j]; cKind[i][j] = 0; rGrid[i][j] = 0; }
    cin.ignore(1000, '\n');
    buildBasins(R, C, DIR, hGrid, cKind, rGrid, bGrid, sR, sC, bCells, bWater, bTot, cM, cP);
    displayBasinMaps(R, C, DIR, hGrid, cKind, bGrid, sR, sC, bCells, bWater, bTot, cM, cP);
}

// ==================== PART 5 ====================

// Multiplies n x n matrices matA and matB modulo 1000003 into matOut.
// Inputs: n, matA[][], matB[][]. Output: matOut[][].
void multMatrices(int n, const long long matA[][MAX_RES],
                  const long long matB[][MAX_RES], long long matOut[][MAX_RES]) {
    long long tempMat[MAX_RES][MAX_RES];
    for (int i = 0; i < n; i++) for (int j = 0; j < n; j++) {
        long long cellSum = 0;
        for (int k = 0; k < n; k++) cellSum = (cellSum + (matA[i][k] * matB[k][j]) % WALK_MOD) % WALK_MOD;
        tempMat[i][j] = cellSum;
    }
    for (int i = 0; i < n; i++) for (int j = 0; j < n; j++) matOut[i][j] = tempMat[i][j];
}

// Recursively computes matA^expK via binary exponentiation and counts multiplications.
// Inputs: n, matA[][], expK. Outputs: matPow[][], multCnt (by ref).
void powerMatrixRec(int n, const long long matA[][MAX_RES], int expK,
                    long long matPow[][MAX_RES], int &multCnt) {
    if (expK == 1) {
        for (int i = 0; i < n; i++) for (int j = 0; j < n; j++) matPow[i][j] = matA[i][j];
        return;
    }
    long long halfPow[MAX_RES][MAX_RES];
    powerMatrixRec(n, matA, expK / 2, halfPow, multCnt);
    multMatrices(n, halfPow, halfPow, matPow); multCnt++;
    if (expK % 2 == 1) { multMatrices(n, matPow, matA, matPow); multCnt++; }
}

// Recursively computes determinant of sizeS x sizeS matrix matM by cofactor expansion.
// Inputs: sizeS, matM[][]. Outputs: determinant, callCnt (by ref).
long long detMatrixRec(int sizeS, const long long matM[][MAX_RES], long long &callCnt) {
    callCnt++;
    if (sizeS == 1) return matM[0][0];
    long long detVal = 0, minorMat[MAX_RES][MAX_RES];
    for (int col = 0; col < sizeS; col++) {
        for (int r = 1; r < sizeS; r++) {
            int subCol = 0;
            for (int c = 0; c < sizeS; c++) if (c != col) minorMat[r - 1][subCol++] = matM[r][c];
        }
        long long subDet = detMatrixRec(sizeS - 1, minorMat, callCnt);
        detVal += (col % 2 == 0) ? (matM[0][col] * subDet) : (-matM[0][col] * subDet);
    }
    return detVal;
}

// Recursively visits all reservoirs reachable from node in adjMat.
// Inputs: node, n, adjMat[][]. Output: marks visited[].
void dfsVisit(int node, int n, const int adjMat[][MAX_RES], int visited[]) {
    visited[node] = 1;
    for (int nxt = 0; nxt < n; nxt++) if (adjMat[node][nxt] && !visited[nxt]) dfsVisit(nxt, n, adjMat, visited);
}

// Recursively tries every group of (n - 1) pipes to count connected spanning trees.
// Inputs: edgeIdx, picked, n, edgeTotal, edgeU[], edgeV[], adjMat[][]. Outputs: subsetCnt, treeCnt.
void searchPipeSubsets(int edgeIdx, int picked, int n, int edgeTotal,
                       const int edgeU[], const int edgeV[], int adjMat[][MAX_RES],
                       long long &subsetCnt, long long &treeCnt) {
    if (picked == n - 1) {
        subsetCnt++;
        int visited[MAX_RES]; for (int i = 0; i < n; i++) visited[i] = 0;
        dfsVisit(0, n, adjMat, visited);
        bool allSeen = true; for (int i = 0; i < n; i++) if (!visited[i]) allSeen = false;
        if (allSeen) treeCnt++;
        return;
    }
    if (edgeIdx == edgeTotal || (edgeTotal - edgeIdx) < (n - 1 - picked)) return;
    adjMat[edgeU[edgeIdx]][edgeV[edgeIdx]] = 1; adjMat[edgeV[edgeIdx]][edgeU[edgeIdx]] = 1;
    searchPipeSubsets(edgeIdx + 1, picked + 1, n, edgeTotal, edgeU, edgeV, adjMat, subsetCnt, treeCnt);
    adjMat[edgeU[edgeIdx]][edgeV[edgeIdx]] = 0; adjMat[edgeV[edgeIdx]][edgeU[edgeIdx]] = 0;
    searchPipeSubsets(edgeIdx + 1, picked, n, edgeTotal, edgeU, edgeV, adjMat, subsetCnt, treeCnt);
}

// Builds Part 5 pipe network, computes walks A^K and pipe plans, and prints P5 SIGNATURE.
// Inputs: rngState (by ref), cmsId, NR, K. Output: sets p5Sig (by ref).
void showPart5(long long &rngState, long long cmsId, int NR, int K, long long &p5Sig) {
    long long adjA[MAX_RES][MAX_RES], sqA[MAX_RES][MAX_RES], walk1[MAX_RES][MAX_RES], walk2[MAX_RES][MAX_RES], lapL[MAX_RES][MAX_RES];
    int edgeU[70], edgeV[70], edgeTotal = 0, mult1 = 0, mult2 = 0, adjMat[MAX_RES][MAX_RES];
    for (int i = 0; i < NR; i++) for (int j = 0; j < NR; j++) { adjA[i][j] = 0; adjMat[i][j] = 0; }
    initPartRng(rngState, cmsId, 5);
    for (int u = 0; u < NR; u++) for (int v = u + 1; v < NR; v++)
        if (randRange(rngState, 1, 100) <= 40) { adjA[u][v] = 1; adjA[v][u] = 1; }
    for (int v = 1; v < NR; v++) {
        bool linked = false; for (int u = 0; u < v; u++) if (adjA[u][v]) linked = true;
        if (!linked) { adjA[v - 1][v] = 1; adjA[v][v - 1] = 1; }
    }
    for (int u = 0; u < NR; u++) for (int v = u + 1; v < NR; v++)
        if (adjA[u][v]) { edgeU[edgeTotal] = u; edgeV[edgeTotal++] = v; }
    multMatrices(NR, adjA, adjA, sqA);
    for (int i = 0; i < NR; i++) for (int j = 0; j < NR; j++) walk1[i][j] = adjA[i][j];
    for (int s = 1; s < K; s++) { multMatrices(NR, walk1, adjA, walk1); mult1++; }
    powerMatrixRec(NR, adjA, K, walk2, mult2);
    for (int i = 0; i < NR - 1; i++) for (int j = 0; j < NR - 1; j++)
        lapL[i][j] = (i == j) ? sqA[i][i] : (adjA[i][j] ? -1 : 0);
    long long detCalls = 0, plansDet = detMatrixRec(NR - 1, lapL, detCalls), subsets = 0, plansBrute = 0;
    searchPipeSubsets(0, 0, NR, edgeTotal, edgeU, edgeV, adjMat, subsets, plansBrute);
    cout << "--- Part 5: Connect the Reservoirs ---\n" << edgeTotal << " pipes:";
    for (int i = 0; i < edgeTotal; i++) cout << " " << (char)('A' + edgeU[i]) << (char)('A' + edgeV[i]);
    cout << "\nDiagonal of A^2:"; for (int i = 0; i < NR; i++) cout << " " << sqA[i][i];
    cout << "\nW (K=" << K << "):\n";
    for (int i = 0; i < NR; i++) { for (int j = 0; j < NR; j++) cout << setw(8) << walk1[i][j]; cout << "\n"; }
    cout << "Mults: M1=" << mult1 << ", M2=" << mult2 << "\nPlans: det=" << plansDet << " (calls=" << detCalls
         << "), brute=" << plansBrute << " (groups=" << subsets << ")\n";
    p5Sig = 0; appendSig(p5Sig, NR); appendSig(p5Sig, edgeTotal);
    for (int i = 0; i < edgeTotal; i++) { appendSig(p5Sig, edgeU[i]); appendSig(p5Sig, edgeV[i]); }
    for (int i = 0; i < NR; i++) for (int j = 0; j < NR; j++) appendSig(p5Sig, walk1[i][j]);
    appendSig(p5Sig, mult1); appendSig(p5Sig, mult2); appendSig(p5Sig, plansDet);
    appendSig(p5Sig, detCalls); appendSig(p5Sig, subsets); appendSig(p5Sig, plansBrute);
    cout << "P5 SIGNATURE = " << p5Sig << "\n\n";
}

// Reads n reservoirs and m pipes from cin and prints pipe plans by both methods.
// Inputs: n, m. Output: prints determinant and brute-force plan counts.
void testCustomPipes(int n, int m) {
    long long adjA[MAX_RES][MAX_RES], lapL[MAX_RES][MAX_RES], detCalls = 0, plansDet = 1, subsets = 0, plansBrute = 0;
    int edgeU[70], edgeV[70], edgeTotal = 0, adjMat[MAX_RES][MAX_RES];
    for (int i = 0; i < n; i++) for (int j = 0; j < n; j++) { adjA[i][j] = 0; adjMat[i][j] = 0; }
    for (int i = 0; i < m; i++) {
        char c1, c2; cin >> c1 >> c2;
        int u = (c1 >= 'a') ? (c1 - 'a') : (c1 - 'A'), v = (c2 >= 'a') ? (c2 - 'a') : (c2 - 'A');
        if (u > v) { int tmp = u; u = v; v = tmp; }
        if (u >= 0 && v < n && u != v && !adjA[u][v]) { adjA[u][v] = 1; adjA[v][u] = 1; edgeU[edgeTotal] = u; edgeV[edgeTotal++] = v; }
    }
    cin.ignore(1000, '\n');
    if (n > 1) {
        for (int i = 0; i < n - 1; i++) for (int j = 0; j < n - 1; j++) {
            int deg = 0; for (int k = 0; k < n; k++) deg += (int)adjA[i][k];
            lapL[i][j] = (i == j) ? deg : (adjA[i][j] ? -1 : 0);
        }
        plansDet = detMatrixRec(n - 1, lapL, detCalls);
        searchPipeSubsets(0, 0, n, edgeTotal, edgeU, edgeV, adjMat, subsets, plansBrute);
    } else plansBrute = 1;
    cout << "TESTPIPES (" << n << "," << m << "): det=" << plansDet << " (calls=" << detCalls
         << "), brute=" << plansBrute << " (groups=" << subsets << ")\n";
}

// ==================== PART 6 ====================

// Compares two null-terminated C-strings for exact equality.
// Inputs: strA[], strB[]. Output: true if equal.
bool sameText(const char strA[], const char strB[]) {
    int i = 0;
    while (strA[i] != '\0' && strB[i] != '\0') { if (strA[i] != strB[i]) return false; i++; }
    return strA[i] == strB[i];
}

// Parses a non-negative integer (max 9 digits); returns false if invalid.
// Input: txt[]. Outputs: outVal (by ref), bool success.
bool readNonNegInt(const char txt[], long long &outVal) {
    int len = 0; while (txt[len] != '\0') len++;
    if (len == 0 || len > 9) return false;
    outVal = 0;
    for (int i = 0; i < len; i++) {
        if (txt[i] < '0' || txt[i] > '9') return false;
        outVal = outVal * 10 + (txt[i] - '0');
    }
    return true;
}

// Encodes basinGrid into RLE SMS report, computes hash, and verifies round-trip decoding.
// Inputs: cmsId, R, C, basinGrid[][]. Outputs: smsLen, smsCount, smsHash, isOk (by ref).
void buildAndCheckSMS(long long cmsId, int R, int C, const char basinGrid[][MAX_COLS],
                      int &smsLen, int &smsCount, long long &smsHash, bool &isOk) {
    char smsBuf[1200]; int pos = 0;
    const char prefix[6] = "KAREZ";
    for (int i = 0; i < 5; i++) smsBuf[pos++] = prefix[i];
    long long div = 100000;
    for (int i = 0; i < 6; i++) { smsBuf[pos++] = '0' + (int)((cmsId / div) % 10); div /= 10; }
    smsBuf[pos++] = ':';
    for (int r = 0; r < R; r++) {
        int c = 0;
        while (c < C) {
            char ch = basinGrid[r][c]; int runCnt = 0;
            while (c < C && basinGrid[r][c] == ch) { runCnt++; c++; }
            if (runCnt > 1) { if (runCnt >= 10) smsBuf[pos++] = '0' + (runCnt / 10); smsBuf[pos++] = '0' + (runCnt % 10); }
            smsBuf[pos++] = ch;
        }
        if (r < R - 1) smsBuf[pos++] = '/';
    }
    smsBuf[pos] = '\0'; smsLen = pos; smsCount = (smsLen + 159) / 160; smsHash = 0;
    for (int i = 0; i < smsLen; i++) smsHash = (smsHash * 131 + (int)smsBuf[i]) % SIG_MOD;
    isOk = true; int idx = 12;
    for (int r = 0; r < R && isOk; r++) {
        int c = 0;
        while (smsBuf[idx] != '\0' && smsBuf[idx] != '/') {
            int runCnt = 0;
            while (smsBuf[idx] >= '0' && smsBuf[idx] <= '9') { runCnt = runCnt * 10 + (smsBuf[idx++] - '0'); }
            if (runCnt == 0) runCnt = 1;
            char ch = smsBuf[idx++];
            for (int k = 0; k < runCnt; k++) { if (c >= C || basinGrid[r][c++] != ch) isOk = false; }
        }
        if (c != C || (r < R - 1 && smsBuf[idx++] != '/')) isOk = false;
    }
    cout << "SMS: " << smsBuf << "\nLength " << smsLen << ", SMS needed " << smsCount << ", hash " << smsHash
         << "\nROUND TRIP: " << (isOk ? "OK" : "FAILED") << "\n";
}

// Runs Part 6 SMS report, basin water supply table, and computes P6 SIGNATURE.
// Inputs: cmsId, N, R, C, mohalla/map/basin data. Output: sets p6Sig (by ref).
void showPart6(long long cmsId, int N, int R, int C, const char firstChar[],
               const char secondChar[], const int codeNum[], const int locRow[],
               const int locCol[], const long long mDemand[], const int cellKind[][MAX_COLS],
               const char basinGrid[][MAX_COLS], int basinTotal,
               const long long basinLitres[], long long &p6Sig) {
    int smsLen = 0, smsCount = 0, cutOffCnt = 0; long long smsHash = 0, delivered = 0, waterLeft = 0, mRecv[20];
    bool isOk = false; char mBasin[20];
    cout << "--- Part 6: The Control Room ---\n";
    buildAndCheckSMS(cmsId, R, C, basinGrid, smsLen, smsCount, smsHash, isOk);
    for (int i = 0; i < N; i++) {
        int rr = (locRow[i] * R) / 100, cc = (locCol[i] * C) / 100;
        if (cellKind[rr][cc] == 2) { mBasin[i] = '#'; mRecv[i] = 0; cutOffCnt++; }
        else mBasin[i] = basinGrid[rr][cc];
    }
    for (int b = 0; b < basinTotal; b++) {
        char bName = (b < 26) ? ('A' + b) : ('a' + b - 26);
        int idxList[20], cnt = 0; long long subDem[20], subGive[20], totDem = 0;
        for (int i = 0; i < N; i++) if (mBasin[i] == bName) { idxList[cnt] = i; subDem[cnt++] = mDemand[i]; totDem += mDemand[i]; }
        if (cnt == 0) { waterLeft += basinLitres[b]; continue; }
        if (totDem <= basinLitres[b]) {
            for (int k = 0; k < cnt; k++) { mRecv[idxList[k]] = subDem[k]; delivered += subDem[k]; }
            waterLeft += (basinLitres[b] - totDem);
        } else {
            policyB(cnt, basinLitres[b], totDem, subDem, subGive);
            for (int k = 0; k < cnt; k++) { mRecv[idxList[k]] = subGive[k]; delivered += subGive[k]; }
        }
    }
    for (int i = 0; i < N; i++) {
        cout << (i + 1) << ". " << firstChar[i] << secondChar[i] << "-" << codeNum[i] << " " << mBasin[i]
             << " " << mDemand[i] << " " << mRecv[i] << " " << ((mRecv[i] * 100) / mDemand[i]) << "%\n";
    }
    cout << "Delivered " << delivered << " L, cut off " << cutOffCnt << ", water left " << waterLeft << " L\n";
    p6Sig = 0; appendSig(p6Sig, smsLen); appendSig(p6Sig, smsCount); appendSig(p6Sig, smsHash);
    for (int i = 0; i < N; i++) { appendSig(p6Sig, (int)mBasin[i]); appendSig(p6Sig, mRecv[i]); }
    appendSig(p6Sig, delivered); appendSig(p6Sig, waterLeft);
    cout << "P6 SIGNATURE = " << p6Sig << "\n\n";
}

// Searches for a mohalla code using binary search and prints details + comparisons.
// Inputs: N, mohalla arrays, queryCode. Output: prints match or not found.
void searchMohallaCode(int N, const char firstChar[], const char secondChar[],
                       const int codeNum[], const char mType[], const int mSize[],
                       const long long mDemand[], const int locRow[], const int locCol[],
                       const char queryCode[]) {
    int idxArr[20]; for (int i = 0; i < N; i++) idxArr[i] = i;
    for (int i = 0; i < N - 1; i++) for (int j = 0; j < N - 1 - i; j++) {
        int a = idxArr[j], b = idxArr[j + 1];
        if (firstChar[b] < firstChar[a] || (firstChar[b] == firstChar[a] && secondChar[b] < secondChar[a]) ||
            (firstChar[b] == firstChar[a] && secondChar[b] == secondChar[a] && codeNum[b] < codeNum[a])) {
            idxArr[j] = b; idxArr[j + 1] = a;
        }
    }
    char upperQuery[MAX_TEXT]; int k = 0;
    while (queryCode[k] != '\0') { upperQuery[k] = (queryCode[k] >= 'a' && queryCode[k] <= 'z') ? (queryCode[k] - 'a' + 'A') : queryCode[k]; k++; }
    upperQuery[k] = '\0';
    int low = 0, high = N - 1, cmpCnt = 0, matchIdx = -1;
    while (low <= high) {
        int mid = (low + high) / 2, m = idxArr[mid]; cmpCnt++;
        char code[7] = {firstChar[m], secondChar[m], '-', (char)('0' + codeNum[m] / 100), (char)('0' + (codeNum[m] / 10) % 10), (char)('0' + codeNum[m] % 10), '\0'};
        if (sameText(code, upperQuery)) { matchIdx = m; break; }
        bool isLess = false; for (int i = 0; i < 6; i++) if (code[i] != upperQuery[i]) { isLess = (code[i] < upperQuery[i]); break; }
        if (isLess) low = mid + 1; else high = mid - 1;
    }
    if (matchIdx != -1) cout << "Found mohalla " << (matchIdx + 1) << " (" << upperQuery << "), " << mType[matchIdx]
                             << ", size " << mSize[matchIdx] << ", demand " << mDemand[matchIdx]
                             << ", loc (" << locRow[matchIdx] << "," << locCol[matchIdx] << "), comparisons=" << cmpCnt << "\n";
    else cout << "Mohalla " << upperQuery << " not found, comparisons=" << cmpCnt << "\n";
}

// Dispatches a single control-room command using switch; returns false on QUIT.
// Inputs: cmdId, tokens, state variables and arrays. Output: bool continue running.
bool runSingleCmd(int cmdId, char tokens[][MAX_TEXT], int tokenCnt, bool &idReady,
                  long long &cmsId, long long &rngState, int &N, int &PCT, int &VAR,
                  int &M, int &Q, int &R, int &C, int &SM, int &DIR, int &KW, int &KB,
                  int &NR, int &K, char mType[], int mSize[], long long mDemand[],
                  char firstChar[], char secondChar[], int codeNum[], int locRow[],
                  int locCol[], long long &totalDemand, int heightGrid[][MAX_COLS],
                  int cellKind[][MAX_COLS], int rainGrid[][MAX_COLS],
                  char basinGrid[][MAX_COLS], int sinkRows[], int sinkCols[],
                  int basinCells[], long long basinLitres[], int &basinTotal, long long sigArr[]) {
    long long arg1 = 0, arg2 = 0, cM = 0, cP = 0, finalSig = 0;
    switch (cmdId) {
        case 0:
            if (tokenCnt < 2) cout << "ERROR: missing value\n";
            else if (!readNonNegInt(tokens[1], arg1)) cout << "ERROR: bad number\n";
            else if (arg1 > 999999) cout << "ERROR: ID must be from 0 to 999999\n";
            else { cmsId = arg1; idReady = true; computeAllParams(cmsId, N, PCT, VAR, M, Q, R, C, SM, DIR, KW, KB, NR, K); showPart0(N, PCT, VAR, M, Q, R, C, SM, DIR, KW, KB, NR, K, sigArr[0]); }
            break;
        case 1: showPart0(N, PCT, VAR, M, Q, R, C, SM, DIR, KW, KB, NR, K, sigArr[0]); break;
        case 2: buildMohallas(rngState, cmsId, N, mType, mSize, mDemand, firstChar, secondChar, codeNum, locRow, locCol, totalDemand); showPart1(N, mType, mSize, mDemand, firstChar, secondChar, codeNum, locRow, locCol, totalDemand, sigArr[1]); break;
        case 3: buildMohallas(rngState, cmsId, N, mType, mSize, mDemand, firstChar, secondChar, codeNum, locRow, locCol, totalDemand); showPart2(N, PCT, VAR, totalDemand, mType, mDemand, sigArr[2]); break;
        case 4: showPart3(rngState, cmsId, M, Q, sigArr[3]); break;
        case 5: showPart4(rngState, cmsId, R, C, SM, DIR, KW, KB, heightGrid, cellKind, rainGrid, basinGrid, sinkRows, sinkCols, basinCells, basinLitres, basinTotal, sigArr[4]); break;
        case 6: showPart5(rngState, cmsId, NR, K, sigArr[5]); break;
        case 7: buildMohallas(rngState, cmsId, N, mType, mSize, mDemand, firstChar, secondChar, codeNum, locRow, locCol, totalDemand); createValleyGrid(rngState, cmsId, R, C, SM, KW, KB, heightGrid, cellKind, rainGrid); buildBasins(R, C, DIR, heightGrid, cellKind, rainGrid, basinGrid, sinkRows, sinkCols, basinCells, basinLitres, basinTotal, cM, cP); showPart6(cmsId, N, R, C, firstChar, secondChar, codeNum, locRow, locCol, mDemand, cellKind, basinGrid, basinTotal, basinLitres, sigArr[6]); break;
        case 8: if (tokenCnt < 2) cout << "ERROR: missing value\n"; else { buildMohallas(rngState, cmsId, N, mType, mSize, mDemand, firstChar, secondChar, codeNum, locRow, locCol, totalDemand); searchMohallaCode(N, firstChar, secondChar, codeNum, mType, mSize, mDemand, locRow, locCol, tokens[1]); } break;
        case 9: if (tokenCnt < 3) cout << "ERROR: missing value\n"; else if (!readNonNegInt(tokens[1], arg1) || !readNonNegInt(tokens[2], arg2)) cout << "ERROR: bad number\n"; else testCustomMap((int)arg1, (int)arg2, DIR); break;
        case 10: if (tokenCnt < 3) cout << "ERROR: missing value\n"; else if (!readNonNegInt(tokens[1], arg1) || !readNonNegInt(tokens[2], arg2)) cout << "ERROR: bad number\n"; else testCustomPipes((int)arg1, (int)arg2); break;
        case 11:
            showPart0(N, PCT, VAR, M, Q, R, C, SM, DIR, KW, KB, NR, K, sigArr[0]); buildMohallas(rngState, cmsId, N, mType, mSize, mDemand, firstChar, secondChar, codeNum, locRow, locCol, totalDemand);
            showPart1(N, mType, mSize, mDemand, firstChar, secondChar, codeNum, locRow, locCol, totalDemand, sigArr[1]); showPart2(N, PCT, VAR, totalDemand, mType, mDemand, sigArr[2]);
            showPart3(rngState, cmsId, M, Q, sigArr[3]); showPart4(rngState, cmsId, R, C, SM, DIR, KW, KB, heightGrid, cellKind, rainGrid, basinGrid, sinkRows, sinkCols, basinCells, basinLitres, basinTotal, sigArr[4]);
            showPart5(rngState, cmsId, NR, K, sigArr[5]); showPart6(cmsId, N, R, C, firstChar, secondChar, codeNum, locRow, locCol, mDemand, cellKind, basinGrid, basinTotal, basinLitres, sigArr[6]);
            for (int i = 0; i < 7; i++) { cout << "P" << i << " SIGNATURE = " << sigArr[i] << "\n"; appendSig(finalSig, sigArr[i]); }
            cout << "FINAL = " << finalSig << "\n"; break;
        case 12: for (int i = 0; i < 7; i++) { cout << "P" << i << " SIGNATURE = " << sigArr[i] << "\n"; appendSig(finalSig, sigArr[i]); } cout << "FINAL = " << finalSig << "\n"; break;
        case 13: cout << "Commands: ID n, PARAMS, PEOPLE, SHARE, TANKER, MAP, PIPES, REPORT, FIND code, TESTMAP r c, TESTPIPES n m, ALL, SIGN, HELP, QUIT\n"; break;
        case 14: return false;
    }
    return true;
}

// Main control room loop reading commands until QUIT or EOF.
// Inputs: stdin command lines. Output: runs KAREZ-26 control room.
int main() {
    cout << "KAREZ-26 by MUHAMMAD SHAJEE, CMS ID 617332.\n";
    int N = 0, PCT = 0, VAR = 0, M = 0, Q = 0, R = 0, C = 0, SM = 0, DIR = 0, KW = 0, KB = 0, NR = 0, K = 0;
    int mSize[20], codeNum[20], locRow[20], locCol[20], heightGrid[MAX_ROWS][MAX_COLS], cellKind[MAX_ROWS][MAX_COLS], rainGrid[MAX_ROWS][MAX_COLS], sinkRows[60], sinkCols[60], basinCells[60], basinTotal = 0;
    char mType[20], firstChar[20], secondChar[20], basinGrid[MAX_ROWS][MAX_COLS], inputLine[MAX_TEXT], tokens[10][MAX_TEXT];
    long long mDemand[20], basinLitres[60], sigArr[7] = {0}, cmsId = 0, rngState = 0, totalDemand = 0;
    bool idReady = false;
    const char cmdNames[15][10] = {"ID","PARAMS","PEOPLE","SHARE","TANKER","MAP","PIPES","REPORT","FIND","TESTMAP","TESTPIPES","ALL","SIGN","HELP","QUIT"};
    while (cin.getline(inputLine, MAX_TEXT)) {
        cout << ">> " << inputLine << "\n";
        int tokenCnt = 0, i = 0;
        while (inputLine[i] != '\0') {
            while (inputLine[i] == ' ' || inputLine[i] == '\t' || inputLine[i] == '\r') i++;
            if (inputLine[i] == '\0') break;
            int j = 0; while (inputLine[i] != '\0' && inputLine[i] != ' ' && inputLine[i] != '\t' && inputLine[i] != '\r') { if (tokenCnt < 10) tokens[tokenCnt][j++] = inputLine[i]; i++; }
            if (tokenCnt < 10) { tokens[tokenCnt][j] = '\0'; tokenCnt++; }
        }
        if (tokenCnt == 0) continue;
        for (int k = 0; tokens[0][k] != '\0'; k++) if (tokens[0][k] >= 'a' && tokens[0][k] <= 'z') tokens[0][k] = tokens[0][k] - 'a' + 'A';
        int cmdId = -1; for (int k = 0; k < 15; k++) if (sameText(tokens[0], cmdNames[k])) { cmdId = k; break; }
        if (cmdId == -1) { cout << "ERROR: unknown command\n"; continue; }
        if (cmdId != 0 && cmdId != 13 && cmdId != 14 && !idReady) { cout << "ERROR: give ID first\n"; continue; }
        if (!runSingleCmd(cmdId, tokens, tokenCnt, idReady, cmsId, rngState, N, PCT, VAR, M, Q, R, C, SM, DIR, KW, KB, NR, K, mType, mSize, mDemand, firstChar, secondChar, codeNum, locRow, locCol, totalDemand, heightGrid, cellKind, rainGrid, basinGrid, sinkRows, sinkCols, basinCells, basinLitres, basinTotal, sigArr)) break;
    }
    return 0;
}
```
