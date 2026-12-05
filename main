/* ============================================================
 * macro.cpp  --  宏录制 / 编辑 / 导出（Win32 + 标准库，无第三方 UI）
 *
 *   · 录制：键盘 + 鼠标按键 + 滚轮，钩子跑在独立线程；
 *           时间轴从"第一个被记录的事件"算 0.000，导出不做填充或裁剪
 *   · 导入：Sky Studio JSON（明文 / 加密）+ 老的"毫秒 键 按下"数字行；
 *           支持把文件直接拖进窗口
 *   · 显示：同一毫秒的多个事件归成一组，一行的"操作"列里用 ＋ 连接
 *   · 编辑：右侧属性面板改完即生效（回车 / 失焦 / 切下拉都算），
 *           删除·插入·上移·下移·时间缩放，撤销 / 重做
 *   · 菜单：文件（导入 / 修改原文件 / 另存为 / 退出）
 *           编辑（撤销 / 重做 / 删除 / 插入 / 上移 / 下移）
 *           帮助（关于）
 *   · 导出：音符谱 Instrument=0（原样写音序号，交给 delta11new 按自己的键位适配），
 *           按键谱 Instrument=4（写 VK，复刻按键）
 *
 *   编译：g++ macro.cpp -o MacroRecorder.exe -mwindows -Wall -Wextra -std=c++14
 *         -finput-charset=UTF-8 -DUNICODE -D_UNICODE -lcomctl32 -lcomdlg32 -static
 * ============================================================ */
#define WIN32_LEAN_AND_MEAN
#define _WIN32_WINNT 0x0601

#include <windows.h>
#include <commctrl.h>
#include <commdlg.h>
#include <shellapi.h>
#include <mutex>
#include <vector>
#include <string>
#include <cstdio>
#include <cstring>
#include <cstdlib>
#include <algorithm>

#ifndef WM_COPYGLOBALDATA
#define WM_COPYGLOBALDATA 0x0049
#endif
#define WM_APP_EVENT   (WM_APP + 1)
#define WM_APP_HOOKERR (WM_APP + 2)

/* --- 工具栏 / 控件 --- */
#define ID_BTN_REC     1001
#define ID_BTN_STOP    1002
#define ID_BTN_SAVE    1003
#define ID_BTN_CLEAR   1004
#define ID_BTN_UNDO    1005
#define ID_BTN_REDO    1006
#define ID_BTN_IMPORT  1007
#define ID_LIST        1010
#define ID_STATUS      1011
#define ID_ST_TOTAL    1012

#define ID_ED_INT      1020
#define ID_CM_KIND     1021
#define ID_ED_KEY      1022
#define ID_BTN_CAP     1023
#define ID_BTN_APPLY   1024
#define ID_BTN_DEL     1030
#define ID_BTN_INS     1031
#define ID_BTN_UP      1032
#define ID_BTN_DOWN    1033
#define ID_ED_SCALE    1040
#define ID_ED_OFF      1041
#define ID_BTN_SCALE   1042

/* --- 菜单项 --- */
#define IDM_FILE_IMPORT   2001
#define IDM_FILE_SAVE     2002
#define IDM_FILE_SAVEAS   2003
#define IDM_FILE_EXIT     2004
#define IDM_EDIT_UNDO     2010
#define IDM_EDIT_REDO     2011
#define IDM_EDIT_DEL      2012
#define IDM_EDIT_INS      2013
#define IDM_EDIT_UP       2014
#define IDM_EDIT_DOWN     2015
#define IDM_HELP_ABOUT    2020
/* --- 转换菜单 --- */
#define IDM_CONV_DIALOG    2030
#define IDM_CONV_KEY2NOTE  2031
#define IDM_CONV_NOTE2KEY  2032
#define IDM_CONV_SCHEME    2040   /* 2040+0/1/2 = 光遇/原神/三角洲 */
#define IDM_CONV_CAPTURE   2050
/* --- 转换窗口里的控件 --- */
#define IDC_CONV_SCHEME    3001
#define IDC_CONV_LIST      3002
#define IDC_CONV_START     3003
#define IDC_CONV_STOP      3004
#define IDC_CONV_SUMMARY   3005
#define IDC_CONV_STATUS    3006
#define IDC_CONV_K2N       3007
#define IDC_CONV_N2K       3008
#define IDC_CONV_CLOSE     3009
#define ID_TIMER_CONVCAP   3

#define ID_TIMER_DRAIN 1
#define ID_TIMER_CAP   2

#define RAW_INSTRUMENT    4
#define PSEUDO_WHEEL_UP   512
#define PSEUDO_WHEEL_DOWN 513

#define UNDO_LIMIT 20

#define APP_TITLE L"宏编辑器"

enum class EventKind { Key, MouseButton, Wheel, Wait };

struct MacroEvent {
    double    absoluteSec;
    double    elapsedSec;
    unsigned  vk;
    bool      isDown;
    EventKind kind;
    int       noteIdx;   /* >=0：简谱音符（第几个音）；-1：普通按键/鼠标 */
    int       holdMs;    /* 音符按住多少毫秒（导出时 ON/OFF 的间隔） */
};

/* 同一毫秒内的多个按键 = 一组（列表按组显示、按组编辑） */
struct EventGroup {
    int start;
    int count;
};

/* ============================================================
 * 状态
 * ============================================================ */
static HWND g_hMain = nullptr, g_hList = nullptr, g_hStatus = nullptr;
static HWND g_stTotal = nullptr;                  /* 列表下方的"总时长" */
static HWND g_btnRec = nullptr, g_btnStop = nullptr, g_btnSave = nullptr, g_btnClear = nullptr;
static HWND g_btnUndo = nullptr, g_btnRedo = nullptr, g_btnImport = nullptr;
static HWND g_edInt = nullptr, g_cmKind = nullptr, g_edKey = nullptr;
static HWND g_btnCap = nullptr, g_btnApply = nullptr;
static HWND g_btnDel = nullptr, g_btnIns = nullptr, g_btnUp = nullptr, g_btnDown = nullptr;
static HWND g_edScale = nullptr, g_edOff = nullptr, g_btnScale = nullptr;
static HWND g_lblInt = nullptr, g_lblKind = nullptr, g_lblKey = nullptr, g_lblScale = nullptr;
static HWND g_lblOff = nullptr;

static HMENU   g_hMenuFile = nullptr, g_hMenuEdit = nullptr;
static HMENU   g_hMenuConv = nullptr, g_hMenuScheme = nullptr;
static HACCEL  g_hAccel = nullptr;

static std::vector<MacroEvent> g_events;
static std::vector<EventGroup> g_groups;
static std::vector<MacroEvent> g_pending;
static std::mutex              g_queueMutex;

static std::vector<std::vector<MacroEvent> > g_undo;
static std::vector<std::vector<MacroEvent> > g_redo;

static HANDLE g_hookThread = nullptr;
static DWORD  g_hookThreadId = 0;
static HHOOK  g_hKb = nullptr, g_hMouse = nullptr;

static double  g_qpcFreq = 0.0;
static bool    g_recording = false;
static bool    g_haveOrigin = false;
static double  g_originSec = 0.0;
static double  g_lastSec = 0.0;
static unsigned char g_keyDown[256] = { 0 };

static bool    g_capturingKey = false;
static HFONT   g_font = nullptr;
static HBRUSH  g_bgBrush = nullptr;
static int     g_selRow = -1;

/* 列表正在重建时，列表通知一律不处理 —— 以前"清空会卡死"就是
 * 在 LVN_ITEMCHANGED 里又去改列表造成的重入。 */
static bool    g_refreshing = false;
/* 属性面板正在回写数据时，不再响应"失焦即应用"，避免递归 */
static bool    g_applying = false;

/* 当前文件：导入时记下来源，另存为时记下目标；Ctrl+S 覆盖它 */
static std::wstring g_curPath;
static bool    g_dirty = false;
static bool    g_foreignWarned = false;

/* ============================================================
 * 计时 / 钩子 -> UI
 * ============================================================ */
static double NowSec() {
    LARGE_INTEGER c;
    QueryPerformanceCounter(&c);
    return g_qpcFreq > 0.0 ? static_cast<double>(c.QuadPart) / g_qpcFreq : 0.0;
}

static void PushEvent(unsigned vk, bool down, EventKind kind) {
    MacroEvent ev;
    double now;
    if (!g_recording) return;
    now = NowSec();
    if (!g_haveOrigin) {
        g_haveOrigin = true;
        g_originSec = now;
        g_lastSec = 0.0;
    }
    ev.absoluteSec = now - g_originSec;
    if (ev.absoluteSec < 0.0) ev.absoluteSec = 0.0;
    ev.elapsedSec = ev.absoluteSec - g_lastSec;
    if (ev.elapsedSec < 0.0) ev.elapsedSec = 0.0;
    g_lastSec = ev.absoluteSec;
    ev.vk = vk;
    ev.isDown = down;
    ev.kind = kind;
    ev.noteIdx = -1;
    ev.holdMs = 30;

    {
        std::lock_guard<std::mutex> lock(g_queueMutex);
        g_pending.push_back(ev);
    }
    if (g_hMain) PostMessageW(g_hMain, WM_APP_EVENT, 0, 0);
}

static void PushKey(unsigned vk, bool down) {
    if (vk >= 256) return;
    if (down) {
        if (g_keyDown[vk]) return;
        g_keyDown[vk] = 1;
    } else {
        if (!g_keyDown[vk]) return;
        g_keyDown[vk] = 0;
    }
    PushEvent(vk, down, EventKind::Key);
}

static bool PointOnOurButton(POINT pt);   /* 定义在下面，鼠标钩子也在用 */

/* 【只在这种情况下丢键盘】鼠标正悬停在本程序按钮上时，敲键是在操作界面
 * （比如用 Space 激活「停止」），不该记进宏里。其它情况一律正常记录。 */
static bool CursorOnOurButton() {
    POINT pt;
    if (!GetCursorPos(&pt)) return false;
    return PointOnOurButton(pt);
}

static LRESULT CALLBACK LowLevelKeyboardProc(int code, WPARAM wParam, LPARAM lParam) {
    if (code == HC_ACTION) {
        const KBDLLHOOKSTRUCT* kb = reinterpret_cast<const KBDLLHOOKSTRUCT*>(lParam);
        if (kb && !(kb->flags & LLKHF_INJECTED) && !CursorOnOurButton()) {
            const bool isDown = (wParam == WM_KEYDOWN || wParam == WM_SYSKEYDOWN);
            const bool isUp = (wParam == WM_KEYUP || wParam == WM_SYSKEYUP);
            if (isDown || isUp) PushKey(static_cast<unsigned>(kb->vkCode), isDown);
        }
    }
    return CallNextHookEx(g_hKb, code, wParam, lParam);
}

/* 只排除"点在本程序按钮上"的那一下（停止/保存…），窗口里其它地方照常记录。
 * 用按钮自己的矩形判断，不调用 WindowFromPoint，避免向别的进程发 WM_NCHITTEST。 */
static bool PointOnOurButton(POINT pt) {
    HWND list[13];
    int i, n = 0;
    list[n++] = g_btnRec;   list[n++] = g_btnStop;  list[n++] = g_btnSave;
    list[n++] = g_btnClear; list[n++] = g_btnUndo;  list[n++] = g_btnRedo;
    list[n++] = g_btnApply; list[n++] = g_btnDel;   list[n++] = g_btnIns;
    list[n++] = g_btnUp;    list[n++] = g_btnDown;  list[n++] = g_btnCap;
    list[n++] = g_btnScale;
    for (i = 0; i < n; ++i) {
        RECT rc;
        if (!list[i]) continue;
        if (!IsWindowEnabled(list[i])) continue;   /* 禁用中的按钮不算：鼠标停在那儿不该影响录制 */
        if (GetWindowRect(list[i], &rc) && PtInRect(&rc, pt)) return true;
    }
    return false;
}

static LRESULT CALLBACK LowLevelMouseProc(int code, WPARAM wParam, LPARAM lParam) {
    if (code == HC_ACTION) {
        const MSLLHOOKSTRUCT* ms = reinterpret_cast<const MSLLHOOKSTRUCT*>(lParam);
        if (ms && !(ms->flags & LLMHF_INJECTED) && !PointOnOurButton(ms->pt)) {
            switch (wParam) {
            case WM_LBUTTONDOWN: PushEvent(VK_LBUTTON, true, EventKind::MouseButton); break;
            case WM_LBUTTONUP:   PushEvent(VK_LBUTTON, false, EventKind::MouseButton); break;
            case WM_RBUTTONDOWN: PushEvent(VK_RBUTTON, true, EventKind::MouseButton); break;
            case WM_RBUTTONUP:   PushEvent(VK_RBUTTON, false, EventKind::MouseButton); break;
            case WM_MBUTTONDOWN: PushEvent(VK_MBUTTON, true, EventKind::MouseButton); break;
            case WM_MBUTTONUP:   PushEvent(VK_MBUTTON, false, EventKind::MouseButton); break;
            case WM_MOUSEWHEEL: {
                const short delta = static_cast<short>(HIWORD(ms->mouseData));
                PushEvent(delta > 0 ? PSEUDO_WHEEL_UP : PSEUDO_WHEEL_DOWN, true, EventKind::Wheel);
                break;
            }
            default:
                break;
            }
        }
    }
    return CallNextHookEx(g_hMouse, code, wParam, lParam);
}

static DWORD WINAPI HookThreadProc(LPVOID param) {
    MSG msg;
    (void)param;

    g_hKb = SetWindowsHookExW(WH_KEYBOARD_LL, LowLevelKeyboardProc, GetModuleHandleW(nullptr), 0);
    g_hMouse = SetWindowsHookExW(WH_MOUSE_LL, LowLevelMouseProc, GetModuleHandleW(nullptr), 0);
    if (!g_hKb || !g_hMouse) {
        if (g_hKb) { UnhookWindowsHookEx(g_hKb); g_hKb = nullptr; }
        if (g_hMouse) { UnhookWindowsHookEx(g_hMouse); g_hMouse = nullptr; }
        if (g_hMain) PostMessageW(g_hMain, WM_APP_HOOKERR, 0, 0);
        return 0;
    }
    while (GetMessageW(&msg, nullptr, 0, 0) > 0) {
        TranslateMessage(&msg);
        DispatchMessageW(&msg);
    }
    if (g_hKb) { UnhookWindowsHookEx(g_hKb); g_hKb = nullptr; }
    if (g_hMouse) { UnhookWindowsHookEx(g_hMouse); g_hMouse = nullptr; }
    return 0;
}

/* ============================================================
 * 文案 / 面板映射
 * ============================================================ */
static std::wstring KeyNameOf(unsigned vk) {
    wchar_t name[64] = { 0 };
    UINT sc = MapVirtualKeyW(vk, MAPVK_VK_TO_VSC);
    LONG lp = static_cast<LONG>(sc) << 16;
    if (GetKeyNameTextW(lp, name, 64) > 0 && name[0] != L'\0') return std::wstring(name);
    wchar_t fallback[32];
    swprintf(fallback, 32, L"VK_%02X", vk);
    return std::wstring(fallback);
}

static std::wstring NoteNameOf(int idx);

static std::wstring DescribeEvent(const MacroEvent& ev) {
    switch (ev.kind) {
    case EventKind::Key:
        if (ev.noteIdx >= 0) {
            wchar_t nb[48];
            swprintf(nb, 48, L"音符 %ls", NoteNameOf(ev.noteIdx).c_str());
            return std::wstring(nb);
        }
        if (ev.vk == 0) return L"仅时间（无按键）";
        return std::wstring(L"键盘 ") + KeyNameOf(ev.vk) + (ev.isDown ? L" 按下" : L" 松开");
    case EventKind::MouseButton: {
        const wchar_t* which = (ev.vk == VK_LBUTTON) ? L"左键"
                             : (ev.vk == VK_RBUTTON) ? L"右键" : L"中键";
        return std::wstring(which) + (ev.isDown ? L" 按下" : L" 松开");
    }
    case EventKind::Wheel:
        return (ev.vk == PSEUDO_WHEEL_UP) ? L"滚轮 向上" : L"滚轮 向下";
    case EventKind::Wait:
    default:
        return L"等待（不按键）";
    }
}

static const wchar_t* const g_kindNames[] = {
    L"键盘 按下", L"键盘 松开",
    L"左键 按下", L"左键 松开",
    L"右键 按下", L"右键 松开",
    L"中键 按下", L"中键 松开",
    L"滚轮 向上", L"滚轮 向下",
    L"等待（不按键）"
};
#define KIND_COUNT 11

static bool ComboToEvent(int idx, MacroEvent& ev) {
    switch (idx) {
    case 0:  ev.kind = EventKind::Key; ev.isDown = true;  return true;
    case 1:  ev.kind = EventKind::Key; ev.isDown = false; return true;
    case 2:  ev.kind = EventKind::MouseButton; ev.vk = VK_LBUTTON; ev.isDown = true;  return true;
    case 3:  ev.kind = EventKind::MouseButton; ev.vk = VK_LBUTTON; ev.isDown = false; return true;
    case 4:  ev.kind = EventKind::MouseButton; ev.vk = VK_RBUTTON; ev.isDown = true;  return true;
    case 5:  ev.kind = EventKind::MouseButton; ev.vk = VK_RBUTTON; ev.isDown = false; return true;
    case 6:  ev.kind = EventKind::MouseButton; ev.vk = VK_MBUTTON; ev.isDown = true;  return true;
    case 7:  ev.kind = EventKind::MouseButton; ev.vk = VK_MBUTTON; ev.isDown = false; return true;
    case 8:  ev.kind = EventKind::Wheel;       ev.vk = PSEUDO_WHEEL_UP;   ev.isDown = true; return true;
    case 9:  ev.kind = EventKind::Wheel;       ev.vk = PSEUDO_WHEEL_DOWN; ev.isDown = true; return true;
    case 10: ev.kind = EventKind::Wait;        ev.vk = 0;                ev.isDown = true; return true;
    default: return false;
    }
}

static int EventToCombo(const MacroEvent& ev) {
    switch (ev.kind) {
    case EventKind::Key:         return ev.isDown ? 0 : 1;
    case EventKind::MouseButton: return (ev.vk == VK_LBUTTON) ? (ev.isDown ? 2 : 3)
                                      : (ev.vk == VK_RBUTTON) ? (ev.isDown ? 4 : 5)
                                      : (ev.isDown ? 6 : 7);
    case EventKind::Wheel:       return (ev.vk == PSEUDO_WHEEL_UP) ? 8 : 9;
    case EventKind::Wait:
    default:                     return 10;
    }
}

/* ============================================================
 * 数据维护
 * ============================================================ */
/* 把"同一毫秒"的连续事件归成一组 */
static void BuildGroups() {
    size_t i;
    g_groups.clear();
    for (i = 0; i < g_events.size(); ++i) {
        const unsigned long ms =
            static_cast<unsigned long>(g_events[i].absoluteSec * 1000.0 + 0.5);
        if (!g_groups.empty()) {
            EventGroup& last = g_groups.back();
            const unsigned long lastMs =
                static_cast<unsigned long>(g_events[last.start].absoluteSec * 1000.0 + 0.5);
            /* 【空白行永远单独成组】"上方插入"插的是间隔 0、不带按键的空行，
             * 它的绝对时间和上一行完全相同。如果照"同毫秒就合并"的规矩，
             * 它会被并进上一行、根本看不见 —— 那插入就失去意义了。 */
            const bool curBlank  = (g_events[i].kind == EventKind::Wait && g_events[i].vk == 0);
            const bool lastBlank = (g_events[last.start].kind == EventKind::Wait &&
                                    g_events[last.start].vk == 0);
            if (ms == lastMs && !curBlank && !lastBlank) { last.count++; continue; }
        }
        EventGroup grp;
        grp.start = static_cast<int>(i);
        grp.count = 1;
        g_groups.push_back(grp);
    }
}

static void RecomputeAbsolute() {
    double acc = 0.0;
    size_t i;
    for (i = 0; i < g_events.size(); ++i) {
        if (g_events[i].elapsedSec < 0.0) g_events[i].elapsedSec = 0.0;
        acc += g_events[i].elapsedSec;
        g_events[i].absoluteSec = acc;
    }
    BuildGroups();
}

static bool GroupRange(int gi, int* start, int* count) {
    if (gi < 0 || gi >= static_cast<int>(g_groups.size())) return false;
    *start = g_groups[gi].start;
    *count = g_groups[gi].count;
    return true;
}

#define SS_KEY32 "TB,R&Q}-ULFXF7={nU7v?fy#Khr9Mhuu"

/* 第 idx 个音 -> 简谱名：低音 1. / 中音 1 / 高音 1' */
static std::wstring NoteNameOf(int idx) {
    wchar_t buf[8];
    const int deg = idx % 7 + 1;
    const int oct = idx / 7;
    if (oct <= 0) swprintf(buf, 8, L"%d.", deg);
    else if (oct == 1) swprintf(buf, 8, L"%d", deg);
    else swprintf(buf, 8, L"%d'", deg);
    return std::wstring(buf);
}

static void ParseScoreJson(const char* buf, long n, std::vector<MacroEvent>* out);

/* 曲谱缓冲 -> 事件：Sky Studio JSON（明文/加密）或老的数字行 */
static void ParseScoreBuffer(const char* buf, long n, std::vector<MacroEvent>* out) {
    if (strstr(buf, "songNotes")) { ParseScoreJson(buf, n, out); return; }
    {
        const char* p = buf;
        int instrument = 0;
        while (p && *p) {
            char line[512];
            const char* nl = strchr(p, '\n');
            size_t len = nl ? static_cast<size_t>(nl - p) : strlen(p);
            unsigned long ms = 0;
            unsigned val = 0;
            int down = 0;
            if (len >= sizeof(line)) len = sizeof(line) - 1;
            memcpy(line, p, len);
            line[len] = 0;
            p = nl ? nl + 1 : nullptr;
            if (line[0] == '#') continue;
            if (strncmp(line, "TotalEvents=", 12) == 0) continue;
            if (strncmp(line, "Instrument=", 11) == 0) { instrument = atoi(line + 11); continue; }
            if (sscanf(line, "%lu %u %d", &ms, &val, &down) != 3) continue;
            {
                MacroEvent ev;
                ZeroMemory(&ev, sizeof(ev));
                ev.absoluteSec = ms / 1000.0;
                ev.isDown = (down != 0);
                ev.holdMs = 30;
                if (instrument == 4) {
                    ev.noteIdx = -1;
                    ev.vk = val;
                    if (val == VK_LBUTTON || val == VK_RBUTTON || val == VK_MBUTTON) ev.kind = EventKind::MouseButton;
                    else if (val == PSEUDO_WHEEL_UP || val == PSEUDO_WHEEL_DOWN) ev.kind = EventKind::Wheel;
                    else if (val == 0) ev.kind = EventKind::Wait;
                    else ev.kind = EventKind::Key;
                } else {
                    ev.kind = EventKind::Key;
                    ev.noteIdx = (val < 21) ? static_cast<int>(val) : -1;
                    ev.isDown = true;
                }
                out->push_back(ev);
            }
        }
    }
}

static void ParseScoreJson(const char* buf, long n, std::vector<MacroEvent>* out) {
    const char* e = buf + n;
    const char* p = strstr(buf, "\"songNotes\"");
    const char* q;
    if (p) {
        p = strchr(p, ':');
        if (!p || p >= e) return;
        p++;
    } else {
        /* 解密出来的就是"事件数组"本身（没有外层 JSON），或文件本身就是裸数组 */
        p = strchr(buf, '[');
        if (!p || p >= e) return;
    }
    while (p < e && (*p == ' ' || *p == '\r' || *p == '\n' || *p == '\t')) p++;
    if (p >= e || *p != '[') return;
    q = p + 1;
    while (q < e && (*q == ' ' || *q == '\r' || *q == '\n' || *q == '\t')) q++;
    if (q < e && *q == '{') {
        while (q < e) {
            const char* st = strstr(q, "\"time\"");
            const char* sk = strstr(q, "\"key\"");
            const char* kk;
            int ms, idx;
            if (!st || !sk || st > e || sk > e) break;
            {
                const char* tv = strchr(st, ':');
                if (!tv) break;
                tv++;
                while (tv < e && (*tv == ' ' || *tv == '\t')) tv++;
                ms = atoi(tv);
            }
            kk = strstr(sk, "Key");
            idx = kk ? atoi(kk + 3) : -1;
            if (idx >= 0 && idx < 21) {
                MacroEvent ev;
                ZeroMemory(&ev, sizeof(ev));
                ev.kind = EventKind::Key;
                ev.isDown = true;
                ev.noteIdx = idx;
                ev.holdMs = 30;
                ev.absoluteSec = ms / 1000.0;
                out->push_back(ev);
            }
            q = (st > sk ? st : sk) + 6;
        }
    } else {
        char* plain = static_cast<char*>(malloc(static_cast<size_t>(n) + 2));
        long len = 0, i = 0;
        if (!plain) return;
        while (q < e && (*q == ' ' || *q == ',')) q++;
        while (q < e && *q != ']') {
            char* endp = nullptr;
            const long v = strtol(q, &endp, 10);
            if (endp == q) break;
            q = endp;
            while (q < e && (*q == ',' || *q == ' ' || *q == '\r' || *q == '\n')) q++;
            plain[len++] = static_cast<char>(v - static_cast<unsigned char>(SS_KEY32[i % 32]) + 100);
            i++;
            if (len > n) break;
        }
        plain[len] = 0;
        ParseScoreJson(plain, len, out);
        free(plain);
    }
}

/* ============================================================
 * 前向声明（互相引用的函数）
 * ============================================================ */
static void PushUndo(void);
static void MarkDirty(void);
static void RefreshList(void);
static void SelectRow(int row);
static void LoadPanel(void);
static void UpdateStatus(void);
static void UpdateButtons(void);
static void RefreshTitle(void);
static void SyncSelection(void);

/* ============================================================
 * 导入
 * ============================================================ */
static void ImportMacro(const wchar_t* preset) {
    wchar_t path[MAX_PATH] = L"";
    OPENFILENAMEW ofn;
    FILE* fp;
    std::vector<MacroEvent> tmp;
    if (preset && preset[0]) {                      /* 拖放进来的路径：跳过对话框 */
        wcsncpy(path, preset, MAX_PATH - 1);
        path[MAX_PATH - 1] = 0;
    } else {
        ZeroMemory(&ofn, sizeof(ofn));
        ofn.lStructSize = sizeof(ofn);
        ofn.hwndOwner = g_hMain;
        ofn.lpstrFilter = L"宏文本/曲谱 (*.txt;*.json)\0*.txt;*.json\0所有文件 (*.*)\0*.*\0";
        ofn.lpstrFile = path;
        ofn.nMaxFile = MAX_PATH;
        ofn.Flags = OFN_FILEMUSTEXIST | OFN_PATHMUSTEXIST | OFN_HIDEREADONLY;
        if (!GetOpenFileNameW(&ofn)) return;
    }
    fp = _wfopen(path, L"rb");
    if (!fp) { MessageBoxW(g_hMain, L"打不开文件。", L"错误", MB_OK | MB_ICONERROR); return; }
    {
        long fsz;
        char* buf;
        fseek(fp, 0, SEEK_END);
        fsz = ftell(fp);
        fseek(fp, 0, SEEK_SET);
        if (fsz <= 0 || fsz > 4 * 1024 * 1024) { fclose(fp); MessageBoxW(g_hMain, L"文件大小异常。", L"错误", MB_OK | MB_ICONERROR); return; }
        buf = static_cast<char*>(malloc(static_cast<size_t>(fsz) + 2));
        if (!buf) { fclose(fp); return; }
        if (fread(buf, 1, static_cast<size_t>(fsz), fp) != static_cast<size_t>(fsz)) {
            fclose(fp);
            free(buf);
            MessageBoxW(g_hMain, L"读取失败。", L"错误", MB_OK | MB_ICONERROR);
            return;
        }
        buf[fsz] = 0;
        fclose(fp);
        if (fsz >= 2 && static_cast<unsigned char>(buf[0]) == 0xFF &&
                        static_cast<unsigned char>(buf[1]) == 0xFE) {
            long i;                          /* UTF-16LE：曲谱 JSON 全是 ASCII，取低字节即可 */
            for (i = 0; i + 1 < fsz; i += 2) buf[i / 2] = buf[i];
            fsz /= 2;
            buf[fsz] = 0;
        } else if (fsz >= 3 && static_cast<unsigned char>(buf[0]) == 0xEF &&
                   static_cast<unsigned char>(buf[1]) == 0xBB &&
                   static_cast<unsigned char>(buf[2]) == 0xBF) {
            memmove(buf, buf + 3, static_cast<size_t>(fsz - 3));
            fsz -= 3;
            buf[fsz] = 0;
        }
        ParseScoreBuffer(buf, fsz, &tmp);
        free(buf);
    }
    if (tmp.empty()) {
        MessageBoxW(g_hMain, L"文件里没有可识别的事件。\r\n\r\n"
                             L"常见原因：加密曲谱解密失败、或不是 Sky Studio / 本程序的 txt。\r\n"
                             L"把文件前几个字符发我可定位（也可以直接在记事本里看开头是不是 [{\"name\"...）。",
                    L"提示", MB_OK | MB_ICONINFORMATION);
        return;
    }
    PushUndo();
    g_events = tmp;
    {
        size_t i;
        double prev = 0.0;
        for (i = 0; i < g_events.size(); ++i) {          /* 绝对时间 -> 间隔 */
            g_events[i].elapsedSec = g_events[i].absoluteSec - prev;
            if (g_events[i].elapsedSec < 0.0) g_events[i].elapsedSec = 0.0;
            prev = g_events[i].absoluteSec;
        }
    }
    RecomputeAbsolute();

    /* 导入的路径就是"原文件"：之后 Ctrl+S 直接覆盖它。
     * 另外记下"它不是本程序格式"，第一次覆盖前会确认一次。
     * 【顺序】路径必须先赋值，否则状态栏会显示"未命名"。 */
    g_curPath = path;
    g_foreignWarned = false;
    g_dirty = false;

    RefreshList();
    g_selRow = g_groups.empty() ? -1 : 0;
    SelectRow(g_selRow);
    RefreshTitle();
    UpdateStatus();
}

/* ============================================================
 * 列表 / 状态栏 / 面板
 * ============================================================ */
static void RefreshList() {
    size_t gi;
    g_refreshing = true;
    SendMessageW(g_hList, WM_SETREDRAW, FALSE, 0);
    ListView_DeleteAllItems(g_hList);
    for (gi = 0; gi < g_groups.size(); ++gi) {
        const EventGroup& grp = g_groups[gi];
        wchar_t tbuf[32];
        std::wstring desc;
        LVITEMW item;
        int idx, k;
        swprintf(tbuf, 32, L"%.3f", g_events[grp.start].elapsedSec);
        for (k = 0; k < grp.count; ++k) {
            wchar_t more[32];
            if (k >= 6) {
                swprintf(more, 32, L"  … （共 %d 个）", grp.count);
                desc += more;
                break;
            }
            if (k > 0) desc += L"  ＋  ";
            desc += DescribeEvent(g_events[grp.start + k]);
        }
        ZeroMemory(&item, sizeof(item));
        item.mask = LVIF_TEXT;
        item.iItem = static_cast<int>(gi);
        item.iSubItem = 0;
        item.pszText = tbuf;
        idx = ListView_InsertItem(g_hList, &item);
        if (idx >= 0) ListView_SetItemText(g_hList, idx, 1, const_cast<LPWSTR>(desc.c_str()));
    }
    SendMessageW(g_hList, WM_SETREDRAW, TRUE, 0);
    InvalidateRect(g_hList, nullptr, TRUE);
    g_refreshing = false;

    if (g_selRow >= static_cast<int>(g_groups.size())) g_selRow = static_cast<int>(g_groups.size()) - 1;
    if (g_selRow < 0 && !g_groups.empty()) g_selRow = 0;
    if (g_selRow >= 0) {
        ListView_SetItemState(g_hList, g_selRow, LVIS_SELECTED | LVIS_FOCUSED, LVIS_SELECTED | LVIS_FOCUSED);
        ListView_EnsureVisible(g_hList, g_selRow, FALSE);
    }
    UpdateButtons();
}

static std::wstring FileBaseName() {
    if (g_curPath.empty()) return std::wstring();
    const size_t slash = g_curPath.find_last_of(L"\\/");
    return (slash == std::wstring::npos) ? g_curPath : g_curPath.substr(slash + 1);
}

static void RefreshTitle() {
    std::wstring t = APP_TITLE;
    const std::wstring fn = FileBaseName();
    if (!fn.empty()) { t += L" - "; t += fn; }
    if (g_dirty) t += L" *";
    if (g_hMain) SetWindowTextW(g_hMain, t.c_str());
}

/* 总时长 = 最后一个事件的绝对时间（时间轴从第一个事件算 0.000）。
 * 1 分钟内显示 "总时长 12.345 秒"，超过 1 分钟显示 "总时长 1 分 15.234 秒"。 */
static void UpdateTotalTime() {
    wchar_t buf[96];
    double total;
    if (!g_stTotal) return;
    if (g_events.empty()) { SetWindowTextW(g_stTotal, L""); return; }
    total = g_events.back().absoluteSec;
    if (total < 0.0) total = 0.0;
    if (total < 60.0) {
        swprintf(buf, 96, L"总时长 %.3f 秒", total);
    } else {
        const int m = static_cast<int>(total / 60.0);
        const double rest = total - static_cast<double>(m) * 60.0;
        swprintf(buf, 96, L"总时长 %d 分 %.3f 秒", m, rest);
    }
    SetWindowTextW(g_stTotal, buf);
}

static void UpdateStatus() {
    wchar_t buf[200];
    const std::wstring fn = FileBaseName();
    swprintf(buf, 200, L"%ls · %ls%ls · 共 %u 条 · 撤销 %u / 重做 %u",
             g_recording ? L"录制中" : L"就绪",
             fn.empty() ? L"未命名" : fn.c_str(),
             g_dirty ? L"（已修改）" : L"",
             static_cast<unsigned>(g_events.size()),
             static_cast<unsigned>(g_undo.size()),
             static_cast<unsigned>(g_redo.size()));
    SetWindowTextW(g_hStatus, buf);
    UpdateTotalTime();          /* 录制中会跟着涨，录制结束后定格；编辑/撤销也会同步 */
}

static void UpdateButtons() {
    const bool idle = !g_recording;
    const bool hasSel = (g_selRow >= 0 && g_selRow < static_cast<int>(g_groups.size()));
    EnableWindow(g_btnRec, idle);
    EnableWindow(g_btnStop, g_recording);
    EnableWindow(g_btnSave, idle);
    EnableWindow(g_btnClear, idle);
    EnableWindow(g_btnImport, idle);
    EnableWindow(g_btnUndo, idle && !g_undo.empty());
    EnableWindow(g_btnRedo, idle && !g_redo.empty());
    EnableWindow(g_btnDel, idle && hasSel);
    EnableWindow(g_btnUp, idle && hasSel);
    EnableWindow(g_btnDown, idle && hasSel);
    EnableWindow(g_btnIns, idle && hasSel);
    EnableWindow(g_btnApply, idle && hasSel);
    EnableWindow(g_btnScale, idle);
    EnableWindow(g_edInt, idle && hasSel);
    EnableWindow(g_cmKind, idle && hasSel);
    EnableWindow(g_edScale, idle);
    EnableWindow(g_edOff, idle);
}

static void LoadPanel() {
    wchar_t buf[64];
    if (g_selRow < 0 || g_selRow >= static_cast<int>(g_groups.size())) {
        SetWindowTextW(g_edInt, L"");
        SetWindowTextW(g_edKey, L"");
        SendMessageW(g_cmKind, CB_SETCURSEL, static_cast<WPARAM>(-1), 0);
        EnableWindow(g_btnCap, FALSE);
        EnableWindow(g_edKey, FALSE);
        UpdateButtons();
        return;
    }
    {
        const MacroEvent& ev = g_events[g_groups[g_selRow].start];
        swprintf(buf, 64, L"%.3f", ev.elapsedSec);
        SetWindowTextW(g_edInt, buf);
        SendMessageW(g_cmKind, CB_SETCURSEL, static_cast<WPARAM>(EventToCombo(ev)), 0);
        if (ev.kind == EventKind::Key) {
            if (ev.noteIdx >= 0) SetWindowTextW(g_edKey, NoteNameOf(ev.noteIdx).c_str());
            else SetWindowTextW(g_edKey, ev.vk ? KeyNameOf(ev.vk).c_str() : L"");
            EnableWindow(g_edKey, TRUE);
            /* 音符行的"键"显示的是简谱名，捕获按键对它没有意义，直接禁用 */
            EnableWindow(g_btnCap, ev.noteIdx < 0);
        } else {
            SetWindowTextW(g_edKey, L"-");
            EnableWindow(g_edKey, FALSE);
            EnableWindow(g_btnCap, FALSE);
        }
    }
    UpdateButtons();
}

/* 选择某一行（-1 = 全不选） */
static void SelectRow(int row) {
    if (row < 0 || row >= static_cast<int>(g_groups.size())) {
        g_selRow = -1;
    } else {
        g_selRow = row;
        ListView_SetItemState(g_hList, row, LVIS_SELECTED | LVIS_FOCUSED, LVIS_SELECTED | LVIS_FOCUSED);
        ListView_EnsureVisible(g_hList, row, FALSE);
    }
    LoadPanel();
}

/* 按需读取选择：动作执行前读一次列表里的真实选中项。
 * 【不再在 LVN_ITEMCHANGED 里重建列表】—— 那正是"清空/编辑会卡死"的原因。 */
static void SyncSelection(void) {
    const int row = ListView_GetNextItem(g_hList, -1, LVNI_SELECTED);
    if (row != g_selRow) {
        g_selRow = row;
        LoadPanel();
        UpdateButtons();
    }
}

/* ============================================================
 * 撤销 / 重做
 * ============================================================ */
static void PushUndo() {
    g_undo.push_back(g_events);
    if (g_undo.size() > UNDO_LIMIT) g_undo.erase(g_undo.begin());
    g_redo.clear();
}

static void MarkDirty() {
    g_dirty = true;
    RefreshTitle();
}

static void DoUndo() {
    if (g_recording || g_undo.empty()) return;
    g_redo.push_back(g_events);
    g_events = g_undo.back();
    g_undo.pop_back();
    RecomputeAbsolute();
    RefreshList();
    if (g_selRow >= static_cast<int>(g_groups.size())) g_selRow = static_cast<int>(g_groups.size()) - 1;
    SelectRow(g_selRow);
    MarkDirty();
    UpdateStatus();
}

static void DoRedo() {
    if (g_recording || g_redo.empty()) return;
    g_undo.push_back(g_events);
    g_events = g_redo.back();
    g_redo.pop_back();
    RecomputeAbsolute();
    RefreshList();
    if (g_selRow >= static_cast<int>(g_groups.size())) g_selRow = static_cast<int>(g_groups.size()) - 1;
    SelectRow(g_selRow);
    MarkDirty();
    UpdateStatus();
}

/* ============================================================
 * 编辑操作
 * ============================================================ */
static void DeleteSel() {
    int start, count;
    if (g_recording) return;
    if (!GroupRange(g_selRow, &start, &count)) return;
    PushUndo();
    g_events.erase(g_events.begin() + start, g_events.begin() + start + count);
    RecomputeAbsolute();
    RefreshList();
    if (g_selRow >= static_cast<int>(g_groups.size())) g_selRow = static_cast<int>(g_groups.size()) - 1;
    if (g_selRow < 0 && !g_groups.empty()) g_selRow = 0;
    SelectRow(g_selRow);
    MarkDirty();
    UpdateStatus();
}

/* 「上方插入」：在选中行上面插一条**空白行**（间隔 0、不带按键），
 * 便于一眼看出新条目在哪，再自己填间隔和动作。
 * 以前是复制一条一模一样的按键，跟原行分不出来，已经改掉。 */
static void InsertBeforeSel() {
    MacroEvent ev;
    if (g_recording) return;
    if (g_selRow < 0 || g_selRow >= static_cast<int>(g_groups.size())) return;
    PushUndo();
    ZeroMemory(&ev, sizeof(ev));
    ev.kind = EventKind::Wait;      /* 等待（不按键）—— 导出时会被跳过，不占时间 */
    ev.vk = 0;
    ev.isDown = true;
    ev.noteIdx = -1;
    ev.holdMs = 30;
    ev.elapsedSec = 0.0;            /* 间隔 0：插进去不改动原有节奏 */
    ev.absoluteSec = 0.0;
    g_events.insert(g_events.begin() + g_groups[g_selRow].start, ev);
    RecomputeAbsolute();
    RefreshList();
    SelectRow(g_selRow);            /* 插在原位置，选中的就是新插入的空行 */
    MarkDirty();
    UpdateStatus();
}

static void MoveSel(int delta) {
    int start, count, otherStart, otherCount, first;
    std::vector<MacroEvent> blockA, blockB, out;
    if (g_recording) return;
    if (!GroupRange(g_selRow, &start, &count)) return;
    if (delta < 0) {
        if (g_selRow == 0) return;
        otherStart = g_groups[g_selRow - 1].start;
        otherCount = g_groups[g_selRow - 1].count;
    } else {
        if (g_selRow + 1 >= static_cast<int>(g_groups.size())) return;
        otherStart = g_groups[g_selRow + 1].start;
        otherCount = g_groups[g_selRow + 1].count;
    }
    PushUndo();
    blockA.assign(g_events.begin() + start, g_events.begin() + start + count);
    blockB.assign(g_events.begin() + otherStart, g_events.begin() + otherStart + otherCount);
    first = (delta < 0) ? otherStart : start;
    out.insert(out.end(), g_events.begin(), g_events.begin() + first);
    if (delta < 0) {
        out.insert(out.end(), blockA.begin(), blockA.end());
        out.insert(out.end(), blockB.begin(), blockB.end());
        out.insert(out.end(), g_events.begin() + start + count, g_events.end());
    } else {
        out.insert(out.end(), blockB.begin(), blockB.end());
        out.insert(out.end(), blockA.begin(), blockA.end());
        out.insert(out.end(), g_events.begin() + otherStart + otherCount, g_events.end());
    }
    g_events.swap(out);
    RecomputeAbsolute();
    RefreshList();
    SelectRow(g_selRow + delta);
    MarkDirty();
    UpdateStatus();
}

/* 属性面板 -> 数据。回车 / 失焦 / 切下拉都会走到这里（改完即生效）。
 * 只有真的变了才压撤销、才标脏。 */
static void ApplyPanel() {
    wchar_t buf[64];
    MacroEvent ev, old;
    int combo;
    double interval;
    bool changed = false;

    if (g_applying || g_recording || g_refreshing) return;
    if (g_selRow < 0 || g_selRow >= static_cast<int>(g_groups.size())) return;

    g_applying = true;

    old = g_events[g_groups[g_selRow].start];
    ev = old;

    GetWindowTextW(g_edInt, buf, 64);
    interval = _wtof(buf);
    if (interval < 0.0) interval = 0.0;
    if (interval > 600.0) interval = 600.0;

    combo = static_cast<int>(SendMessageW(g_cmKind, CB_GETCURSEL, 0, 0));
    if (combo >= 0 && combo < KIND_COUNT) ComboToEvent(combo, ev);

    /* 键留空 = 只插入时间（等价于「等待」）：这正是"允许只改时间"的入口 */
    if (ev.kind == EventKind::Key) {
        wchar_t kt[40];
        GetWindowTextW(g_edKey, kt, 40);
        if (kt[0] == 0) {
            ev.kind = EventKind::Wait;
            ev.vk = 0;
        } else if (ev.noteIdx >= 0) {
            /* 音符行的"键"框显示的是简谱名，手改无效，忽略 */
        } else if (_wcsicmp(kt, KeyNameOf(ev.vk).c_str()) != 0) {
            const SHORT kv = VkKeyScanW(kt[0]);
            if (kv != -1) ev.vk = static_cast<unsigned>(kv & 0xFF);
        }
    }

    if (interval != old.elapsedSec) changed = true;
    if (ev.kind != old.kind || ev.isDown != old.isDown || ev.vk != old.vk) changed = true;

    if (changed) {
        if (ev.kind == EventKind::Wait) ev.noteIdx = -1;
        ev.elapsedSec = interval;
        PushUndo();
        g_events[g_groups[g_selRow].start] = ev;
        RecomputeAbsolute();
        RefreshList();
        SelectRow(g_selRow);
        MarkDirty();
        UpdateStatus();
    } else {
        LoadPanel();                 /* 回填：写错键名时把显示恢复成真值 */
    }

    g_applying = false;
}

static void ScaleAll() {
    wchar_t buf[64];
    double factor, offsetMs;
    size_t i;
    if (g_recording || g_events.empty()) return;
    GetWindowTextW(g_edScale, buf, 64);
    factor = _wtof(buf);
    GetWindowTextW(g_edOff, buf, 64);
    offsetMs = _wtof(buf);
    if (factor <= 0.0) factor = 1.0;
    PushUndo();
    for (i = 0; i < g_events.size(); ++i) {
        g_events[i].elapsedSec = g_events[i].elapsedSec * factor + offsetMs / 1000.0;
        if (g_events[i].elapsedSec < 0.0) g_events[i].elapsedSec = 0.0;
    }
    RecomputeAbsolute();
    RefreshList();
    SelectRow(g_selRow);
    MarkDirty();
    UpdateStatus();
}

/* ============================================================
 * 键捕获（面板里的「捕获」按钮）
 * ============================================================ */
static void StartKeyCapture() {
    if (g_recording) return;
    if (g_selRow < 0 || g_selRow >= static_cast<int>(g_groups.size())) return;
    if (g_events[g_groups[g_selRow].start].kind != EventKind::Key) return;
    if (g_events[g_groups[g_selRow].start].noteIdx >= 0) return;   /* 音符行不改键 */
    g_capturingKey = true;
    EnableWindow(g_btnCap, FALSE);
    SetWindowTextW(g_edKey, L"请按键…");
    SetTimer(g_hMain, ID_TIMER_CAP, 20, nullptr);
}

static void StopKeyCapture(unsigned vk) {
    KillTimer(g_hMain, ID_TIMER_CAP);
    g_capturingKey = false;
    EnableWindow(g_btnCap, TRUE);
    if (g_selRow >= 0 && g_selRow < static_cast<int>(g_groups.size())) {
        MacroEvent& ev = g_events[g_groups[g_selRow].start];
        PushUndo();
        ev.kind = EventKind::Key;
        ev.vk = vk;
        ev.noteIdx = -1;
        RecomputeAbsolute();
        RefreshList();
        SelectRow(g_selRow);
        MarkDirty();
        UpdateStatus();
    }
}

static void PollKeyCapture() {
    unsigned vk;
    for (vk = 0x08; vk < 0xFF; ++vk) {
        if (vk == VK_LBUTTON || vk == VK_RBUTTON || vk == VK_MBUTTON) continue;
        if (vk == VK_SHIFT || vk == VK_CONTROL || vk == VK_MENU) continue;
        if (GetAsyncKeyState(static_cast<int>(vk)) & 0x8000) {
            StopKeyCapture(vk);
            return;
        }
    }
}

/* ============================================================
 * 录制
 * ============================================================ */
static void DrainQueue() {
    std::vector<MacroEvent> batch;
    {
        std::lock_guard<std::mutex> lock(g_queueMutex);
        if (g_pending.empty()) return;
        batch.swap(g_pending);
    }
    g_events.insert(g_events.end(), batch.begin(), batch.end());
    RecomputeAbsolute();
    RefreshList();
    if (!g_groups.empty()) SelectRow(static_cast<int>(g_groups.size()) - 1);
    MarkDirty();
    UpdateStatus();
}

static void StartRecording() {
    if (g_recording) return;
    {
        std::lock_guard<std::mutex> lock(g_queueMutex);
        g_pending.clear();
    }
    if (!g_events.empty()) PushUndo();
    g_events.clear();
    g_groups.clear();
    g_selRow = -1;
    RefreshList();
    LoadPanel();
    ZeroMemory(g_keyDown, sizeof(g_keyDown));
    g_haveOrigin = false;
    g_originSec = 0.0;
    g_lastSec = 0.0;
    g_recording = true;

    g_hookThread = CreateThread(nullptr, 0, HookThreadProc, nullptr, 0, &g_hookThreadId);
    if (!g_hookThread) {
        g_recording = false;
        MessageBoxW(g_hMain, L"无法创建钩子线程。", L"错误", MB_OK | MB_ICONERROR);
        return;
    }
    SetTimer(g_hMain, ID_TIMER_DRAIN, 50, nullptr);
    UpdateButtons();
    UpdateStatus();
}

static void StopRecording() {
    if (!g_recording) return;
    g_recording = false;
    if (g_hookThread) {
        PostThreadMessageW(g_hookThreadId, WM_QUIT, 0, 0);
        WaitForSingleObject(g_hookThread, 3000);
        CloseHandle(g_hookThread);
        g_hookThread = nullptr;
        g_hookThreadId = 0;
    }
    KillTimer(g_hMain, ID_TIMER_DRAIN);
    DrainQueue();
    g_recording = false;
    UpdateButtons();
    MarkDirty();
    UpdateStatus();
}

/* ============================================================
 * 导出
 * ============================================================ */
static bool WriteScoreFile(const wchar_t* path) {
    HANDLE hFile;
    DWORD written = 0;
    std::string body;
    char line[128];
    size_t i;
    unsigned count = 0;
    int hasNotes = 0;

    for (i = 0; i < g_events.size(); ++i)
        if (g_events[i].kind == EventKind::Key && g_events[i].noteIdx >= 0) { hasNotes = 1; break; }

    /* 音符谱：原样写回音序号（Instrument=0），由 delta11new 按它自己的键位去适配游戏；
     * 纯按键谱：写 VK（Instrument=4）。两条路互不混合。 */
    for (i = 0; i < g_events.size(); ++i) {
        const MacroEvent& ev = g_events[i];
        const unsigned long ms = static_cast<unsigned long>(ev.absoluteSec * 1000.0 + 0.5);
        if (ev.kind == EventKind::Wait) continue;
        if (hasNotes && ev.noteIdx < 0) continue;          /* 音符谱里不混按键 */
        if (ev.kind == EventKind::Key && ev.noteIdx < 0 && ev.vk == 0) continue;
        if (ev.kind == EventKind::Key && ev.noteIdx >= 0) {
            _snprintf(line, sizeof(line), "%lu %d 1\r\n", ms, ev.noteIdx);   /* 音序号原样写回 */
            body += line;
            continue;
        }
        _snprintf(line, sizeof(line), "%lu %u %d\r\n", ms, ev.vk, ev.isDown ? 1 : 0);
        body += line;
    }
    {
        char head[96];
        for (i = 0; i < body.size(); ++i) if (body[i] == '\n') ++count;
        _snprintf(head, sizeof(head), "# SkyToDelta Recording\r\nTotalEvents=%u\r\nInstrument=%d\r\n",
                  count, hasNotes ? 0 : RAW_INSTRUMENT);
        body = std::string(head) + body;
    }

    hFile = CreateFileW(path, GENERIC_WRITE, 0, nullptr, CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL, nullptr);
    if (hFile == INVALID_HANDLE_VALUE) return false;
    {
        const bool ok = WriteFile(hFile, body.data(), static_cast<DWORD>(body.size()), &written, nullptr) != 0;
        CloseHandle(hFile);
        return ok && written == static_cast<DWORD>(body.size());
    }
}

/* 目标文件是不是本程序自己的格式（开头应是 "# SkyToDelta Recording"）。
 * 文件不存在 = 视为自己的（不警告）。 */
static bool FileLooksOurs(const wchar_t* path) {
    HANDLE h;
    char buf[32];
    DWORD got = 0;
    static const char kMagic[] = "# SkyToDelta Recording";
    h = CreateFileW(path, GENERIC_READ, FILE_SHARE_READ, nullptr, OPEN_EXISTING, 0, nullptr);
    if (h == INVALID_HANDLE_VALUE) return true;
    ReadFile(h, buf, sizeof(buf), &got, nullptr);
    CloseHandle(h);
    if (got < sizeof(kMagic) - 1) return false;
    return memcmp(buf, kMagic, sizeof(kMagic) - 1) == 0;
}

static bool DoSaveAs() {
    wchar_t path[MAX_PATH];
    OPENFILENAMEW ofn;
    if (g_recording) return false;
    if (g_events.empty()) {
        MessageBoxW(g_hMain, L"还没有任何记录。", L"提示", MB_OK | MB_ICONINFORMATION);
        return false;
    }
    path[0] = 0;
    if (!g_curPath.empty()) {
        wcsncpy(path, g_curPath.c_str(), MAX_PATH - 1);
        path[MAX_PATH - 1] = 0;
    } else {
        lstrcpynW(path, L"macro.txt", MAX_PATH);
    }
    ZeroMemory(&ofn, sizeof(ofn));
    ofn.lStructSize = sizeof(ofn);
    ofn.hwndOwner = g_hMain;
    ofn.lpstrFilter = L"宏文本 (*.txt)\0*.txt\0所有文件 (*.*)\0*.*\0";
    ofn.lpstrFile = path;
    ofn.nMaxFile = MAX_PATH;
    ofn.lpstrDefExt = L"txt";
    ofn.Flags = OFN_OVERWRITEPROMPT | OFN_PATHMUSTEXIST | OFN_HIDEREADONLY;
    if (!GetSaveFileNameW(&ofn)) return false;
    if (!WriteScoreFile(path)) {
        MessageBoxW(g_hMain, L"写文件失败。", L"错误", MB_OK | MB_ICONERROR);
        return false;
    }
    g_curPath = path;
    g_dirty = false;
    g_foreignWarned = false;
    RefreshTitle();
    UpdateStatus();
    return true;
}

/* 「修改原文件」：覆盖导入来源 / 上次另存为的路径；没有路径时转为另存为 */
static bool DoSave() {
    if (g_recording) return false;
    if (g_events.empty()) {
        MessageBoxW(g_hMain, L"还没有任何记录。", L"提示", MB_OK | MB_ICONINFORMATION);
        return false;
    }
    if (g_curPath.empty()) return DoSaveAs();

    /* 原文件不是本程序格式（比如导入的是 Sky Studio 的 json）：
     * 覆盖会把原曲谱改成宏格式，先确认一次。 */
    if (!FileLooksOurs(g_curPath.c_str()) && !g_foreignWarned) {
        const int r = MessageBoxW(g_hMain,
            L"这个路径不是本程序导出的宏文本：\r\n\r\n"
            L"原文件可能是曲谱（JSON）或别的格式，覆盖后原内容会变成宏文本。\r\n\r\n"
            L"确定覆盖吗？（想保留原文件请点「否」，再用「另存为」）",
            L"修改原文件", MB_YESNO | MB_ICONWARNING);
        if (r != IDYES) return false;
        g_foreignWarned = true;
    }
    if (!WriteScoreFile(g_curPath.c_str())) {
        MessageBoxW(g_hMain, L"写文件失败。", L"错误", MB_OK | MB_ICONERROR);
        return false;
    }
    g_dirty = false;
    RefreshTitle();
    UpdateStatus();
    return true;
}

/* ============================================================
 * 界面
 * ============================================================ */
static HMENU BuildMenuBar() {
    HMENU bar = CreateMenu();
    HMENU file = CreatePopupMenu();
    HMENU edit = CreatePopupMenu();
    HMENU conv = CreatePopupMenu();
    HMENU scheme = CreatePopupMenu();
    HMENU help = CreatePopupMenu();

    AppendMenuW(file, MF_STRING, IDM_FILE_IMPORT, L"导入(&I)...\tCtrl+O");
    AppendMenuW(file, MF_STRING, IDM_FILE_SAVE,   L"修改原文件(&S)\tCtrl+S");
    AppendMenuW(file, MF_STRING, IDM_FILE_SAVEAS, L"另存为(&A)...\tCtrl+Shift+S");
    AppendMenuW(file, MF_SEPARATOR, 0, nullptr);
    AppendMenuW(file, MF_STRING, IDM_FILE_EXIT,   L"退出(&X)\tAlt+F4");

    AppendMenuW(edit, MF_STRING, IDM_EDIT_UNDO, L"撤销(&U)\tCtrl+Z");
    AppendMenuW(edit, MF_STRING, IDM_EDIT_REDO, L"重做(&R)\tCtrl+Y");
    AppendMenuW(edit, MF_SEPARATOR, 0, nullptr);
    AppendMenuW(edit, MF_STRING, IDM_EDIT_DEL,  L"删除(&D)\tDel");
    AppendMenuW(edit, MF_STRING, IDM_EDIT_INS,  L"上方插入(&I)\tIns");
    AppendMenuW(edit, MF_SEPARATOR, 0, nullptr);
    AppendMenuW(edit, MF_STRING, IDM_EDIT_UP,   L"上移(&P)\tAlt+↑");
    AppendMenuW(edit, MF_STRING, IDM_EDIT_DOWN, L"下移(&N)\tAlt+↓");

    AppendMenuW(help, MF_STRING, IDM_HELP_ABOUT, L"关于(&A)");

    /* 转换：键位方案 / 自定义捕获 / 两个方向的转换全收在这里 */
    AppendMenuW(conv, MF_STRING, IDM_CONV_DIALOG, L"键位转换(&T)...\tCtrl+T");
    AppendMenuW(conv, MF_SEPARATOR, 0, nullptr);
    AppendMenuW(scheme, MF_STRING, IDM_CONV_SCHEME + 0, L"光遇 15 键");
    AppendMenuW(scheme, MF_STRING, IDM_CONV_SCHEME + 1, L"原神 21 键");
    AppendMenuW(scheme, MF_STRING, IDM_CONV_SCHEME + 2, L"三角洲 21 键（鼠标修饰）");
    AppendMenuW(scheme, MF_SEPARATOR, 0, nullptr);
    AppendMenuW(scheme, MF_STRING, IDM_CONV_CAPTURE, L"自定义键位捕获...");
    AppendMenuW(conv, MF_POPUP, reinterpret_cast<UINT_PTR>(scheme), L"键位方案(&S)");
    AppendMenuW(conv, MF_SEPARATOR, 0, nullptr);
    AppendMenuW(conv, MF_STRING, IDM_CONV_KEY2NOTE, L"按键 → 音符(&K)");
    AppendMenuW(conv, MF_STRING, IDM_CONV_NOTE2KEY, L"音符 → 按键(&N)");

    AppendMenuW(bar, MF_POPUP, reinterpret_cast<UINT_PTR>(file), L"文件(&F)");
    AppendMenuW(bar, MF_POPUP, reinterpret_cast<UINT_PTR>(edit), L"编辑(&E)");
    AppendMenuW(bar, MF_POPUP, reinterpret_cast<UINT_PTR>(conv), L"转换(&C)");
    AppendMenuW(bar, MF_POPUP, reinterpret_cast<UINT_PTR>(help), L"帮助(&H)");

    g_hMenuFile = file;
    g_hMenuEdit = edit;
    g_hMenuConv = conv;
    g_hMenuScheme = scheme;
    return bar;
}

static void ShowAbout() {
    MessageBoxW(g_hMain,
        L"嘻嘻觉得软件有用给up投个币呀\r\n\r\n"
        L"B站uid: 475823101\r\n"
        L"B站抖音同名: 念櫟\r\n"
        L"QQ群: 660743240",
        L"关于", MB_OK | MB_ICONINFORMATION);
}

static HWND MakeButton(HWND parent, const wchar_t* text, int id, int x, int y, int w, int h) {
    return CreateWindowW(L"BUTTON", text, WS_CHILD | WS_VISIBLE | WS_TABSTOP,
                         x, y, w, h, parent, (HMENU)(INT_PTR)id, nullptr, nullptr);
}

static HWND MakeLabel(HWND parent, const wchar_t* text, int x, int y, int w, int h) {
    return CreateWindowW(L"STATIC", text, WS_CHILD | WS_VISIBLE | SS_LEFT,
                         x, y, w, h, parent, nullptr, nullptr, nullptr);
}

static void CreateChildren(HWND hwnd) {
    int i;
    g_hList = CreateWindowExW(WS_EX_CLIENTEDGE, WC_LISTVIEWW, L"",
                  WS_CHILD | WS_VISIBLE | WS_HSCROLL | WS_VSCROLL | LVS_REPORT | LVS_SINGLESEL | LVS_SHOWSELALWAYS,
                  14, 58, 590, 430, hwnd, (HMENU)(INT_PTR)ID_LIST, nullptr, nullptr);
    ListView_SetExtendedListViewStyle(g_hList, LVS_EX_FULLROWSELECT | LVS_EX_DOUBLEBUFFER);
    {
        LVCOLUMNW col;
        ZeroMemory(&col, sizeof(col));
        col.mask = LVCF_TEXT | LVCF_WIDTH;
        col.pszText = const_cast<LPWSTR>(L"间隔(s)");
        col.cx = 90;
        ListView_InsertColumn(g_hList, 0, &col);
        col.pszText = const_cast<LPWSTR>(L"操作");
        col.cx = 2400;                     /* 比可视区宽 -> 出现横向滚动条，长组也能看全 */
        ListView_InsertColumn(g_hList, 1, &col);
    }

    g_btnRec   = MakeButton(hwnd, L"● 录制", ID_BTN_REC, 14, 14, 96, 32);
    g_btnStop  = MakeButton(hwnd, L"■ 停止", ID_BTN_STOP, 116, 14, 96, 32);
    g_btnSave  = MakeButton(hwnd, L"保存", ID_BTN_SAVE, 218, 14, 104, 32);
    g_btnClear = MakeButton(hwnd, L"清空", ID_BTN_CLEAR, 328, 14, 76, 32);
    g_btnImport = MakeButton(hwnd, L"导入", ID_BTN_IMPORT, 410, 14, 76, 32);
    g_btnUndo  = MakeButton(hwnd, L"? 撤销", ID_BTN_UNDO, 494, 14, 90, 32);
    g_btnRedo  = MakeButton(hwnd, L"? 重做", ID_BTN_REDO, 590, 14, 90, 32);

    g_lblInt   = MakeLabel(hwnd, L"间隔（秒）", 620, 62, 120, 20);
    g_edInt    = CreateWindowExW(WS_EX_CLIENTEDGE, L"EDIT", L"",
                    WS_CHILD | WS_VISIBLE | ES_AUTOHSCROLL, 620, 84, 150, 26,
                    hwnd, (HMENU)(INT_PTR)ID_ED_INT, nullptr, nullptr);
    g_lblKind  = MakeLabel(hwnd, L"动作", 620, 118, 120, 20);
    g_cmKind   = CreateWindowW(L"COMBOBOX", L"",
                    WS_CHILD | WS_VISIBLE | WS_VSCROLL | CBS_DROPDOWNLIST, 620, 140, 150, 220,
                    hwnd, (HMENU)(INT_PTR)ID_CM_KIND, nullptr, nullptr);
    for (i = 0; i < KIND_COUNT; ++i)
        SendMessageW(g_cmKind, CB_ADDSTRING, 0, reinterpret_cast<LPARAM>(g_kindNames[i]));

    g_lblKey   = MakeLabel(hwnd, L"键", 620, 174, 120, 20);
    g_edKey    = CreateWindowExW(WS_EX_CLIENTEDGE, L"EDIT", L"",
                    WS_CHILD | WS_VISIBLE | ES_AUTOHSCROLL, 620, 196, 92, 26,
                    hwnd, (HMENU)(INT_PTR)ID_ED_KEY, nullptr, nullptr);
    g_btnCap   = MakeButton(hwnd, L"捕获", ID_BTN_CAP, 718, 196, 52, 26);

    g_btnApply = MakeButton(hwnd, L"应用修改", ID_BTN_APPLY, 620, 232, 150, 30);
    g_btnDel   = MakeButton(hwnd, L"删除", ID_BTN_DEL, 620, 268, 72, 30);
    g_btnIns   = MakeButton(hwnd, L"上方插入", ID_BTN_INS, 698, 268, 72, 30);
    g_btnUp    = MakeButton(hwnd, L"上移", ID_BTN_UP, 620, 304, 72, 30);
    g_btnDown  = MakeButton(hwnd, L"下移", ID_BTN_DOWN, 698, 304, 72, 30);

    /* 客户区只有 794 宽：标签文字再长就会被窗口边缘裁掉，
     * 所以「倍率 / 偏移」拆成两个短标签，各自压在自己输入框上方。 */
    g_lblScale = MakeLabel(hwnd, L"倍率", 620, 342, 72, 20);
    g_lblOff   = MakeLabel(hwnd, L"偏移(ms)", 698, 342, 80, 20);
    g_edScale  = CreateWindowExW(WS_EX_CLIENTEDGE, L"EDIT", L"1.0",
                    WS_CHILD | WS_VISIBLE | ES_AUTOHSCROLL, 620, 364, 72, 26,
                    hwnd, (HMENU)(INT_PTR)ID_ED_SCALE, nullptr, nullptr);
    g_edOff    = CreateWindowExW(WS_EX_CLIENTEDGE, L"EDIT", L"0",
                    WS_CHILD | WS_VISIBLE | ES_AUTOHSCROLL, 698, 364, 72, 26,
                    hwnd, (HMENU)(INT_PTR)ID_ED_OFF, nullptr, nullptr);
    g_btnScale = MakeButton(hwnd, L"缩放全部", ID_BTN_SCALE, 620, 398, 150, 30);

    /* 总时长：贴在列表正下方、按列表宽度居中（不放到右侧按钮那一列下面）。
     * 列表 14..604，宽 590，所以这里同样从 14 起、宽 590，用 SS_CENTER 居中。 */
    g_stTotal = CreateWindowW(L"STATIC", L"", WS_CHILD | WS_VISIBLE | SS_CENTER,
                              14, 492, 590, 22, hwnd, (HMENU)(INT_PTR)ID_ST_TOTAL, nullptr, nullptr);

    g_hStatus = CreateWindowW(L"STATIC", L"就绪", WS_CHILD | WS_VISIBLE | SS_LEFT,
                              14, 520, 760, 22, hwnd, (HMENU)(INT_PTR)ID_STATUS, nullptr, nullptr);

    {
        HWND all[] = { g_hList, g_hStatus, g_stTotal, g_btnRec, g_btnStop, g_btnSave, g_btnClear,
                       g_btnUndo, g_btnRedo, g_btnImport, g_edInt, g_cmKind, g_edKey, g_btnCap,
                       g_btnApply, g_btnDel, g_btnIns, g_btnUp, g_btnDown,
                       g_edScale, g_edOff, g_btnScale,
                       g_lblInt, g_lblKind, g_lblKey, g_lblScale, g_lblOff };
        for (i = 0; i < static_cast<int>(sizeof(all) / sizeof(all[0])); ++i)
            if (all[i] && g_font) SendMessageW(all[i], WM_SETFONT, reinterpret_cast<WPARAM>(g_font), TRUE);
    }
    UpdateButtons();
    UpdateStatus();
}

/* ============================================================
 * 转换：按键 <-> 音符（游戏琴键位）
 *
 *   光遇 15 键   : Y U I O P H J | K L ; N M , . | /
 *                  -> 低音1..7, 中音1..7, 高音1
 *   原神 21 键   : Z X C V B N M | A S D F G H J | Q W E R T Y U
 *                  -> 低音1..7, 中音1..7, 高音1..7
 *   三角洲 21 键 : 左键+Z X C V B N M | Z X C V B N M | 右键+Z X C V B N M
 *                  -> 低音1..7（左键），中音1..7（裸按），高音1..7（右键）
 *   自定义       : 从 低音1 开始依次按键，填到 高音7 自动停；键位数量不同可手动停
 *
 *   音符序号沿用列表那一套：0..6 = 低音1..7，7..13 = 中音1..7，14..20 = 高音1..7
 * ============================================================ */
#define MAX_SLOTS      21
#define CONV_HOLD_MS   30      /* 音符 -> 按键：每个键按住多少毫秒 */

struct SlotKey {
    unsigned mod;   /* 0 = 不用修饰键；否则 VK_LBUTTON / VK_RBUTTON / VK_MBUTTON */
    unsigned vk;
};

static const SlotKey kSchemeSky[15] = {
    { 0, 'Y' }, { 0, 'U' }, { 0, 'I' }, { 0, 'O' }, { 0, 'P' }, { 0, 'H' }, { 0, 'J' },
    { 0, 'K' }, { 0, 'L' }, { 0, VK_OEM_1 }, { 0, 'N' }, { 0, 'M' },
    { 0, VK_OEM_COMMA }, { 0, VK_OEM_PERIOD }, { 0, VK_OEM_2 }
};

static const SlotKey kSchemeGenshin[21] = {
    { 0, 'Z' }, { 0, 'X' }, { 0, 'C' }, { 0, 'V' }, { 0, 'B' }, { 0, 'N' }, { 0, 'M' },
    { 0, 'A' }, { 0, 'S' }, { 0, 'D' }, { 0, 'F' }, { 0, 'G' }, { 0, 'H' }, { 0, 'J' },
    { 0, 'Q' }, { 0, 'W' }, { 0, 'E' }, { 0, 'R' }, { 0, 'T' }, { 0, 'Y' }, { 0, 'U' }
};

static const SlotKey kSchemeDelta[21] = {
    { VK_LBUTTON, 'Z' }, { VK_LBUTTON, 'X' }, { VK_LBUTTON, 'C' }, { VK_LBUTTON, 'V' },
    { VK_LBUTTON, 'B' }, { VK_LBUTTON, 'N' }, { VK_LBUTTON, 'M' },
    { 0, 'Z' }, { 0, 'X' }, { 0, 'C' }, { 0, 'V' }, { 0, 'B' }, { 0, 'N' }, { 0, 'M' },
    { VK_RBUTTON, 'Z' }, { VK_RBUTTON, 'X' }, { VK_RBUTTON, 'C' }, { VK_RBUTTON, 'V' },
    { VK_RBUTTON, 'B' }, { VK_RBUTTON, 'N' }, { VK_RBUTTON, 'M' }
};

static const wchar_t* const kSchemeNames[4] = {
    L"光遇 15 键", L"原神 21 键", L"三角洲 21 键（鼠标修饰）", L"自定义"
};

static SlotKey g_custom[MAX_SLOTS];
static int     g_customCount = 0;
static int     g_layoutIdx = 0;          /* 0 光遇 / 1 原神 / 2 三角洲 / 3 自定义 */

static HWND g_convWnd = nullptr, g_convCombo = nullptr, g_convList = nullptr;
static HWND g_convSummary = nullptr, g_convStatus = nullptr;
static bool g_convCapturing = false;
static bool g_convArmed = false;
static unsigned g_convLastVk = 0;
static int  g_convNext = 0;
static INT_PTR g_convResult = 0;

static int CurrentLayoutCount() {
    if (g_layoutIdx == 0) return 15;
    if (g_layoutIdx == 1) return 21;
    if (g_layoutIdx == 2) return 21;
    return g_customCount;
}

static const SlotKey* CurrentLayoutSlots() {
    if (g_layoutIdx == 0) return kSchemeSky;
    if (g_layoutIdx == 1) return kSchemeGenshin;
    if (g_layoutIdx == 2) return kSchemeDelta;
    return g_custom;
}

/* 0 -> 低音1，6 -> 低音7，7 -> 中音1 … 20 -> 高音7 */
static std::wstring SlotLabel(int idx) {
    wchar_t buf[32];
    static const wchar_t* const kOct[3] = { L"低音", L"中音", L"高音" };
    int oct = idx / 7;
    if (oct < 0) oct = 0;
    if (oct > 2) oct = 2;
    swprintf(buf, 32, L"%ls%d", kOct[oct], idx % 7 + 1);
    return std::wstring(buf);
}

static std::wstring SlotKeyLabel(const SlotKey& sk) {
    std::wstring s;
    if (!sk.vk) return L"（未设置）";
    if (sk.mod == VK_LBUTTON) s = L"左键+";
    else if (sk.mod == VK_RBUTTON) s = L"右键+";
    else if (sk.mod == VK_MBUTTON) s = L"中键+";
    return s + KeyNameOf(sk.vk);
}

static std::wstring LayoutSummary() {
    wchar_t buf[224];
    const int n = CurrentLayoutCount();
    if (g_layoutIdx == 3) {
        if (n <= 0) return L"自定义：还没捕获任何键（点「开始捕获」，从 低音1 依次按到 高音7）";
        swprintf(buf, 224, L"自定义：共 %d 个音（%ls … %ls）",
                 n, SlotLabel(0).c_str(), SlotLabel(n - 1).c_str());
        return std::wstring(buf);
    }
    if (g_layoutIdx == 2) {
        swprintf(buf, 224, L"共 21 个音：低音1-7 带左键、中音1-7 裸按、高音1-7 带右键");
    } else if (g_layoutIdx == 0) {
        swprintf(buf, 224, L"共 15 个音：低音1-7、中音1-7、高音1");
    } else {
        swprintf(buf, 224, L"共 21 个音：低音1-7、中音1-7、高音1-7");
    }
    return std::wstring(buf);
}

/* ---------- 配置（macro.ini，和 exe 放一起） ---------- */
static std::wstring ConvertIniPath() {
    wchar_t p[MAX_PATH] = { 0 };
    wchar_t* slash;
    GetModuleFileNameW(nullptr, p, MAX_PATH);
    slash = wcsrchr(p, L'\\');
    if (slash) *(slash + 1) = 0;
    return std::wstring(p) + L"macro.ini";
}

static void SaveConvertConfig() {
    const std::wstring ini = ConvertIniPath();
    std::wstring custom;
    wchar_t buf[32];
    int i;
    swprintf(buf, 32, L"%d", g_layoutIdx);
    WritePrivateProfileStringW(L"Convert", L"Layout", buf, ini.c_str());
    for (i = 0; i < g_customCount; ++i) {
        wchar_t one[32];
        swprintf(one, 32, L"%u:%u,", g_custom[i].mod, g_custom[i].vk);
        custom += one;
    }
    WritePrivateProfileStringW(L"Convert", L"Custom", custom.c_str(), ini.c_str());
}

static void LoadConvertConfig() {
    const std::wstring ini = ConvertIniPath();
    wchar_t buf[512] = { 0 };
    const wchar_t* p;
    int n = 0;
    g_layoutIdx = GetPrivateProfileIntW(L"Convert", L"Layout", 0, ini.c_str());
    if (g_layoutIdx < 0 || g_layoutIdx > 3) g_layoutIdx = 0;
    GetPrivateProfileStringW(L"Convert", L"Custom", L"", buf, 511, ini.c_str());
    p = buf;
    while (*p && n < MAX_SLOTS) {
        unsigned mod = 0, vk = 0;
        if (swscanf(p, L"%u:%u", &mod, &vk) != 2 || vk == 0) break;
        g_custom[n].mod = mod;
        g_custom[n].vk = vk;
        ++n;
        while (*p && *p != L',') ++p;
        if (*p == L',') ++p;
    }
    g_customCount = n;
}

/* ---------- 两个转换 ---------- */
struct ByAbsTime {
    bool operator()(const MacroEvent& a, const MacroEvent& b) const {
        return a.absoluteSec < b.absoluteSec;
    }
};

static MacroEvent MakeKeyEvent(unsigned vk, bool down, double t) {
    MacroEvent e;
    ZeroMemory(&e, sizeof(e));
    e.kind = EventKind::Key;
    e.vk = vk;
    e.isDown = down;
    e.noteIdx = -1;
    e.holdMs = CONV_HOLD_MS;
    e.absoluteSec = t;
    return e;
}

static MacroEvent MakeMouseEvent(unsigned vk, bool down, double t) {
    MacroEvent e;
    ZeroMemory(&e, sizeof(e));
    e.kind = EventKind::MouseButton;
    e.vk = vk;
    e.isDown = down;
    e.noteIdx = -1;
    e.holdMs = CONV_HOLD_MS;
    e.absoluteSec = t;
    return e;
}

/* 绝对时间 -> 间隔（列表显示的是间隔） */
static void RebuildElapsedFromAbsolute() {
    double prev = 0.0;
    size_t i;
    for (i = 0; i < g_events.size(); ++i) {
        g_events[i].elapsedSec = g_events[i].absoluteSec - prev;
        if (g_events[i].elapsedSec < 0.0) g_events[i].elapsedSec = 0.0;
        prev = g_events[i].absoluteSec;
    }
}

/* 按键 -> 音符：返回 -1 不能转，0 没匹配，>0 转换出的音符数 */
static int ConvertKeyToNote() {
    std::vector<MacroEvent> out;
    bool lmb = false, rmb = false, mmb = false;
    const int n = CurrentLayoutCount();
    const SlotKey* slots = CurrentLayoutSlots();
    int matched = 0;
    size_t i;

    if (g_recording || g_events.empty() || n <= 0) return -1;

    for (i = 0; i < g_events.size(); ++i) {
        const MacroEvent& ev = g_events[i];
        if (ev.kind == EventKind::MouseButton) {
            if (ev.vk == VK_LBUTTON) lmb = ev.isDown;
            else if (ev.vk == VK_RBUTTON) rmb = ev.isDown;
            else if (ev.vk == VK_MBUTTON) mmb = ev.isDown;
            continue;
        }
        if (ev.kind != EventKind::Key || !ev.isDown) continue;
        if (ev.noteIdx >= 0) continue;             /* 已经是音符行 */
        {
            const unsigned wantMod = lmb ? static_cast<unsigned>(VK_LBUTTON)
                                   : rmb ? static_cast<unsigned>(VK_RBUTTON)
                                   : mmb ? static_cast<unsigned>(VK_MBUTTON) : 0u;
            int found = -1, k;
            for (k = 0; k < n; ++k)
                if (slots[k].vk == ev.vk && slots[k].mod == wantMod) { found = k; break; }
            if (found < 0 && wantMod != 0u)
                for (k = 0; k < n; ++k)
                    if (slots[k].vk == ev.vk && slots[k].mod == 0u) { found = k; break; }
            if (found < 0) continue;
            {
                MacroEvent nv;
                ZeroMemory(&nv, sizeof(nv));
                nv.kind = EventKind::Key;
                nv.isDown = true;
                nv.noteIdx = found;
                nv.holdMs = CONV_HOLD_MS;
                nv.absoluteSec = ev.absoluteSec;
                out.push_back(nv);
                ++matched;
            }
        }
    }
    if (matched == 0) return 0;

    PushUndo();
    g_events.swap(out);
    RebuildElapsedFromAbsolute();
    RecomputeAbsolute();
    RefreshList();
    g_selRow = g_groups.empty() ? -1 : 0;
    SelectRow(g_selRow);
    MarkDirty();
    UpdateStatus();
    return matched;
}

/* 音符 -> 按键：每个音生成 键按下 / 键松开（按住 CONV_HOLD_MS），
 * 带修饰键的方案再补 鼠标按下 / 松开。返回 -1 不能转，0 没匹配，>0 生成的音符数 */
static int ConvertNoteToKey() {
    std::vector<MacroEvent> out;
    const int n = CurrentLayoutCount();
    const SlotKey* slots = CurrentLayoutSlots();
    const double hold = static_cast<double>(CONV_HOLD_MS) / 1000.0;
    int made = 0, skipped = 0;
    size_t i;

    if (g_recording || g_events.empty() || n <= 0) return -1;

    for (i = 0; i < g_events.size(); ++i) {
        const MacroEvent& ev = g_events[i];
        if (ev.kind == EventKind::Key && ev.noteIdx >= 0) {
            if (ev.noteIdx >= n) { ++skipped; continue; }
            {
                const SlotKey& sk = slots[ev.noteIdx];
                const double t = ev.absoluteSec;
                if (sk.mod) out.push_back(MakeMouseEvent(sk.mod, true, t));
                out.push_back(MakeKeyEvent(sk.vk, true, t));
                out.push_back(MakeKeyEvent(sk.vk, false, t + hold));
                if (sk.mod) out.push_back(MakeMouseEvent(sk.mod, false, t + hold));
                ++made;
            }
        } else if (ev.kind == EventKind::Wait) {
            /* 空白行没有按键，转换时丢掉 */
        } else {
            out.push_back(ev);      /* 其它事件原样留着 */
        }
    }
    if (made == 0) return 0;

    /* 同一时刻的先后顺序要保持：修饰键按下 -> 键按下 -> 键松开 -> 修饰键松开 */
    std::stable_sort(out.begin(), out.end(), ByAbsTime());

    PushUndo();
    g_events.swap(out);
    RebuildElapsedFromAbsolute();
    RecomputeAbsolute();
    RefreshList();
    g_selRow = g_groups.empty() ? -1 : 0;
    SelectRow(g_selRow);
    MarkDirty();
    UpdateStatus();

    if (skipped > 0) {
        wchar_t msg[256];
        swprintf(msg, 256,
                 L"有 %d 个音符超出了当前方案的范围（当前方案只有 %d 个音），已跳过。\r\n"
                 L"要转全 21 个音，请换「原神」或「三角洲」，或自己捕获一套键位。",
                 skipped, n);
        MessageBoxW(g_hMain, msg, L"转换", MB_OK | MB_ICONINFORMATION);
    }
    return made;
}

static void CmdConvertKeyToNote() {
    const int r = ConvertKeyToNote();
    if (r < 0) {
        MessageBoxW(g_hMain, L"列表里没有内容；或者当前方案是「自定义」但一个键都没捕获。",
                    L"按键 → 音符", MB_OK | MB_ICONINFORMATION);
        return;
    }
    if (r == 0) {
        MessageBoxW(g_hMain, L"没有找到能匹配当前键位方案的按键。\r\n\r\n"
                             L"检查一下：方案选对了没有？录的是这个游戏的键吗？",
                    L"按键 → 音符", MB_OK | MB_ICONINFORMATION);
        return;
    }
}

static void CmdConvertNoteToKey() {
    const int r = ConvertNoteToKey();
    if (r < 0) {
        MessageBoxW(g_hMain, L"列表里没有内容；或者当前方案是「自定义」但一个键都没捕获。",
                    L"音符 → 按键", MB_OK | MB_ICONINFORMATION);
        return;
    }
    if (r == 0) {
        MessageBoxW(g_hMain, L"列表里没有可转换的音符。\r\n\r\n"
                             L"「音符 → 按键」只处理带简谱名的行（比如 音符 4.）。",
                    L"音符 → 按键", MB_OK | MB_ICONINFORMATION);
        return;
    }
}

/* ============================================================
 * 转换窗口（模态）
 * ============================================================ */
static void RefreshConvView() {
    int i;
    const int n = (g_layoutIdx == 3) ? MAX_SLOTS : CurrentLayoutCount();
    const SlotKey* slots = CurrentLayoutSlots();
    if (!g_convWnd || !g_convList) return;
    SendMessageW(g_convList, LB_RESETCONTENT, 0, 0);
    for (i = 0; i < n; ++i) {
        wchar_t line[160];
        if (g_layoutIdx == 3) {
            if (i < g_customCount && g_custom[i].vk)
                swprintf(line, 160, L"%ls  →  %ls", SlotLabel(i).c_str(), SlotKeyLabel(g_custom[i]).c_str());
            else
                swprintf(line, 160, L"%ls  →  （未设置）", SlotLabel(i).c_str());
        } else {
            swprintf(line, 160, L"%ls  →  %ls", SlotLabel(i).c_str(), SlotKeyLabel(slots[i]).c_str());
        }
        SendMessageW(g_convList, LB_ADDSTRING, 0, reinterpret_cast<LPARAM>(line));
    }
    SetWindowTextW(g_convSummary, LayoutSummary().c_str());
}

static void SetConvStatus(const wchar_t* text) {
    if (g_convStatus) SetWindowTextW(g_convStatus, text);
}

static bool SkipCaptureVk(unsigned vk) {
    if (vk == VK_LBUTTON || vk == VK_RBUTTON || vk == VK_MBUTTON) return true;
    if (vk == VK_SHIFT || vk == VK_CONTROL || vk == VK_MENU) return true;
    if (vk == VK_LWIN || vk == VK_RWIN) return true;
    return false;
}

static bool AnyCapturableKeyDown() {
    unsigned vk;
    for (vk = 0x08; vk < 0xFF; ++vk) {
        if (SkipCaptureVk(vk)) continue;
        if (GetAsyncKeyState(static_cast<int>(vk)) & 0x8000) return true;
    }
    return false;
}

static void StopConvCapture() {
    if (!g_convCapturing) return;
    KillTimer(g_convWnd, ID_TIMER_CONVCAP);
    g_convCapturing = false;
    g_convLastVk = 0;
    g_convArmed = false;
    if (g_convNext > 0) {
        g_customCount = g_convNext;
        g_layoutIdx = 3;
        SaveConvertConfig();
    }
    {
        wchar_t msg[128];
        if (g_customCount > 0)
            swprintf(msg, 128, L"已捕获 %d 个音（%ls … %ls）", g_customCount,
                     SlotLabel(0).c_str(), SlotLabel(g_customCount - 1).c_str());
        else
            swprintf(msg, 128, L"没有捕获到任何键。");
        SetConvStatus(msg);
    }
    RefreshConvView();
}

static void OnConvKey(unsigned vk) {
    if (g_convNext >= MAX_SLOTS) { StopConvCapture(); return; }
    g_custom[g_convNext].mod = 0;
    g_custom[g_convNext].vk = vk;
    ++g_convNext;
    g_convLastVk = vk;
    g_customCount = g_convNext;
    RefreshConvView();
    {
        wchar_t msg[160];
        if (g_convNext >= MAX_SLOTS) {
            swprintf(msg, 160, L"已到 高音7，自动停止捕获（共 %d 个音）", g_convNext);
            SetConvStatus(msg);
            StopConvCapture();
            return;
        }
        swprintf(msg, 160, L"下一个：%ls（已捕获 %d 个）",
                 SlotLabel(g_convNext).c_str(), g_convNext);
        SetConvStatus(msg);
    }
}

static void StartConvCapture() {
    if (g_convCapturing) return;
    g_layoutIdx = 3;
    if (g_convCombo) SendMessageW(g_convCombo, CB_SETCURSEL, 3, 0);
    g_customCount = 0;
    g_convNext = 0;
    g_convLastVk = 0;
    g_convArmed = false;
    g_convCapturing = true;
    SetConvStatus(L"请从 低音1 开始依次按键…（松开上一个键再按下一个）");
    RefreshConvView();
    SetTimer(g_convWnd, ID_TIMER_CONVCAP, 15, nullptr);
}

static void PollConvCapture() {
    unsigned vk;
    if (!g_convCapturing) return;
    if (g_convLastVk && (GetAsyncKeyState(static_cast<int>(g_convLastVk)) & 0x8000))
        return;                                  /* 上一个键还按着，等松开 */
    if (!g_convArmed) {
        if (AnyCapturableKeyDown()) return;      /* 起始时先等所有键松开 */
        g_convArmed = true;
        return;
    }
    for (vk = 0x08; vk < 0xFF; ++vk) {
        if (SkipCaptureVk(vk)) continue;
        if (GetAsyncKeyState(static_cast<int>(vk)) & 0x8000) { OnConvKey(vk); return; }
    }
}

static LRESULT CALLBACK ConvWndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam) {
    switch (msg) {
    case WM_CREATE: {
        int i;
        HWND h;
        g_convWnd = hwnd;
        h = CreateWindowW(L"STATIC", L"键位方案", WS_CHILD | WS_VISIBLE | SS_LEFT,
                          16, 14, 160, 20, hwnd, nullptr, nullptr, nullptr);
        if (g_font) SendMessageW(h, WM_SETFONT, reinterpret_cast<WPARAM>(g_font), TRUE);
        g_convCombo = CreateWindowW(L"COMBOBOX", L"",
                        WS_CHILD | WS_VISIBLE | WS_VSCROLL | CBS_DROPDOWNLIST,
                        16, 36, 250, 200, hwnd, (HMENU)(INT_PTR)IDC_CONV_SCHEME, nullptr, nullptr);
        for (i = 0; i < 4; ++i) {
            SendMessageW(g_convCombo, CB_ADDSTRING, 0,
                         reinterpret_cast<LPARAM>(kSchemeNames[i]));
        }
        SendMessageW(g_convCombo, CB_SETCURSEL, static_cast<WPARAM>(g_layoutIdx), 0);
        if (g_font) SendMessageW(g_convCombo, WM_SETFONT, reinterpret_cast<WPARAM>(g_font), TRUE);

        g_convSummary = CreateWindowW(L"STATIC", L"", WS_CHILD | WS_VISIBLE | SS_LEFT,
                                      16, 68, 530, 40, hwnd,
                                      (HMENU)(INT_PTR)IDC_CONV_SUMMARY, nullptr, nullptr);
        if (g_font) SendMessageW(g_convSummary, WM_SETFONT, reinterpret_cast<WPARAM>(g_font), TRUE);

        h = CreateWindowW(L"STATIC", L"键位对照（低音1 → 高音7）", WS_CHILD | WS_VISIBLE | SS_LEFT,
                          16, 112, 300, 20, hwnd, nullptr, nullptr, nullptr);
        if (g_font) SendMessageW(h, WM_SETFONT, reinterpret_cast<WPARAM>(g_font), TRUE);

        g_convList = CreateWindowExW(WS_EX_CLIENTEDGE, L"LISTBOX", L"",
                        WS_CHILD | WS_VISIBLE | WS_VSCROLL | LBS_NOINTEGRALHEIGHT,
                        16, 134, 320, 230, hwnd, (HMENU)(INT_PTR)IDC_CONV_LIST, nullptr, nullptr);
        if (g_font) SendMessageW(g_convList, WM_SETFONT, reinterpret_cast<WPARAM>(g_font), TRUE);

        h = CreateWindowW(L"BUTTON", L"开始捕获", WS_CHILD | WS_VISIBLE | WS_TABSTOP,
                          352, 134, 120, 32, hwnd, (HMENU)(INT_PTR)IDC_CONV_START, nullptr, nullptr);
        if (g_font) SendMessageW(h, WM_SETFONT, reinterpret_cast<WPARAM>(g_font), TRUE);
        h = CreateWindowW(L"BUTTON", L"停止捕获", WS_CHILD | WS_VISIBLE | WS_TABSTOP,
                          352, 172, 120, 32, hwnd, (HMENU)(INT_PTR)IDC_CONV_STOP, nullptr, nullptr);
        if (g_font) SendMessageW(h, WM_SETFONT, reinterpret_cast<WPARAM>(g_font), TRUE);

        g_convStatus = CreateWindowW(L"STATIC", L"", WS_CHILD | WS_VISIBLE | SS_LEFT,
                                     352, 212, 194, 84, hwnd,
                                     (HMENU)(INT_PTR)IDC_CONV_STATUS, nullptr, nullptr);
        if (g_font) SendMessageW(g_convStatus, WM_SETFONT, reinterpret_cast<WPARAM>(g_font), TRUE);

        h = CreateWindowW(L"BUTTON", L"按键 → 音符", WS_CHILD | WS_VISIBLE | WS_TABSTOP,
                          16, 378, 150, 32, hwnd, (HMENU)(INT_PTR)IDC_CONV_K2N, nullptr, nullptr);
        if (g_font) SendMessageW(h, WM_SETFONT, reinterpret_cast<WPARAM>(g_font), TRUE);
        h = CreateWindowW(L"BUTTON", L"音符 → 按键", WS_CHILD | WS_VISIBLE | WS_TABSTOP,
                          176, 378, 150, 32, hwnd, (HMENU)(INT_PTR)IDC_CONV_N2K, nullptr, nullptr);
        if (g_font) SendMessageW(h, WM_SETFONT, reinterpret_cast<WPARAM>(g_font), TRUE);
        h = CreateWindowW(L"BUTTON", L"关闭", WS_CHILD | WS_VISIBLE | WS_TABSTOP,
                          416, 378, 130, 32, hwnd, (HMENU)(INT_PTR)IDC_CONV_CLOSE, nullptr, nullptr);
        if (g_font) SendMessageW(h, WM_SETFONT, reinterpret_cast<WPARAM>(g_font), TRUE);

        RefreshConvView();
        return 0;
    }

    case WM_COMMAND: {
        const int id = LOWORD(wParam);
        const int code = HIWORD(wParam);
        if (id == IDC_CONV_SCHEME && code == CBN_SELCHANGE) {
            const int sel = static_cast<int>(SendMessageW(g_convCombo, CB_GETCURSEL, 0, 0));
            if (sel >= 0 && sel < 4) {
                g_layoutIdx = sel;
                if (g_layoutIdx != 3 && g_convCapturing) StopConvCapture();
                SaveConvertConfig();
                RefreshConvView();
                if (g_layoutIdx == 3 && g_customCount == 0)
                    SetConvStatus(L"自定义还没键位：点「开始捕获」，从 低音1 依次按");
                else
                    SetConvStatus(L"");
            }
            return 0;
        }
        if (code == 0) {
            switch (id) {
            case IDC_CONV_START: StartConvCapture(); return 0;
            case IDC_CONV_STOP:  StopConvCapture(); return 0;
            case IDC_CONV_K2N:   CmdConvertKeyToNote(); return 0;
            case IDC_CONV_N2K:   CmdConvertNoteToKey(); return 0;
            case IDC_CONV_CLOSE: PostMessageW(hwnd, WM_CLOSE, 0, 0); return 0;
            default: break;
            }
        }
        return 0;
    }

    case WM_TIMER:
        if (wParam == ID_TIMER_CONVCAP) PollConvCapture();
        return 0;

    case WM_CTLCOLORSTATIC:
        SetBkColor(reinterpret_cast<HDC>(wParam), RGB(246, 247, 249));
        return reinterpret_cast<LRESULT>(g_bgBrush);

    case WM_CLOSE:
        StopConvCapture();
        DestroyWindow(hwnd);
        return 0;

    case WM_DESTROY:
        g_convWnd = nullptr;
        g_convCombo = nullptr;
        g_convList = nullptr;
        g_convSummary = nullptr;
        g_convStatus = nullptr;
        /* 唤醒外面那个模态循环 */
        if (g_hMain) PostMessageW(g_hMain, WM_NULL, 0, 0);
        return 0;

    default: break;
    }
    return DefWindowProcW(hwnd, msg, wParam, lParam);
}

static void ShowConvertDialog() {
    static bool registered = false;
    MSG msg;
    HWND dlg;

    if (g_convWnd) { SetForegroundWindow(g_convWnd); return; }

    if (!registered) {
        WNDCLASSEXW wc;
        ZeroMemory(&wc, sizeof(wc));
        wc.cbSize = sizeof(wc);
        wc.lpfnWndProc = ConvWndProc;
        wc.hInstance = GetModuleHandleW(nullptr);
        wc.hCursor = LoadCursorW(nullptr, (LPCWSTR)IDC_ARROW);
        wc.hbrBackground = CreateSolidBrush(RGB(246, 247, 249));
        wc.lpszClassName = L"MacroConvertWnd";
        if (!RegisterClassExW(&wc)) return;
        registered = true;
    }

    dlg = CreateWindowExW(WS_EX_DLGMODALFRAME, L"MacroConvertWnd", L"键位转换",
                          WS_OVERLAPPED | WS_CAPTION | WS_SYSMENU,
                          CW_USEDEFAULT, CW_USEDEFAULT, 582, 456,
                          g_hMain, nullptr, GetModuleHandleW(nullptr), nullptr);
    if (!dlg) return;

    EnableWindow(g_hMain, FALSE);
    ShowWindow(dlg, SW_SHOW);
    UpdateWindow(dlg);

    g_convResult = 0;
    while (g_convWnd && GetMessageW(&msg, nullptr, 0, 0) > 0) {
        if (!IsDialogMessageW(dlg, &msg)) {
            TranslateMessage(&msg);
            DispatchMessageW(&msg);
        }
    }

    EnableWindow(g_hMain, TRUE);
    SetForegroundWindow(g_hMain);
    UpdateButtons();
    UpdateStatus();
}

/* ============================================================
 * 命令（菜单 / 工具栏共用）
 * ============================================================ */
static void CmdClear() {
    if (g_recording) return;
    if (g_events.empty()) return;
    PushUndo();
    g_events.clear();
    g_groups.clear();
    g_selRow = -1;
    RefreshList();
    LoadPanel();
    MarkDirty();
    UpdateStatus();
}

static void CmdDelete() { SyncSelection(); DeleteSel(); }
static void CmdInsert() { SyncSelection(); InsertBeforeSel(); }
static void CmdUp()     { SyncSelection(); MoveSel(-1); }
static void CmdDown()   { SyncSelection(); MoveSel(1); }

static void RunCommand(int id) {
    switch (id) {
    case ID_BTN_REC:    StartRecording(); break;
    case ID_BTN_STOP:   StopRecording(); break;
    case ID_BTN_SAVE:   DoSave(); break;
    case ID_BTN_IMPORT: ImportMacro(nullptr); break;
    case ID_BTN_CLEAR:  CmdClear(); break;
    case ID_BTN_UNDO:   DoUndo(); break;
    case ID_BTN_REDO:   DoRedo(); break;
    case ID_BTN_APPLY:  SyncSelection(); ApplyPanel(); break;
    case ID_BTN_DEL:    CmdDelete(); break;
    case ID_BTN_INS:    CmdInsert(); break;
    case ID_BTN_UP:     CmdUp(); break;
    case ID_BTN_DOWN:   CmdDown(); break;
    case ID_BTN_SCALE:  ScaleAll(); break;
    case ID_BTN_CAP:    StartKeyCapture(); break;

    case IDM_FILE_IMPORT: ImportMacro(nullptr); break;
    case IDM_FILE_SAVE:   DoSave(); break;
    case IDM_FILE_SAVEAS: DoSaveAs(); break;
    case IDM_FILE_EXIT:   PostMessageW(g_hMain, WM_CLOSE, 0, 0); break;

    case IDM_EDIT_UNDO: DoUndo(); break;
    case IDM_EDIT_REDO: DoRedo(); break;
    case IDM_EDIT_DEL:  CmdDelete(); break;
    case IDM_EDIT_INS:  CmdInsert(); break;
    case IDM_EDIT_UP:   CmdUp(); break;
    case IDM_EDIT_DOWN: CmdDown(); break;

    /* --- 转换 --- */
    case IDM_CONV_DIALOG:  ShowConvertDialog(); break;
    case IDM_CONV_KEY2NOTE: CmdConvertKeyToNote(); break;
    case IDM_CONV_NOTE2KEY: CmdConvertNoteToKey(); break;
    case IDM_CONV_CAPTURE:  ShowConvertDialog(); break;
    case IDM_CONV_SCHEME + 0:
    case IDM_CONV_SCHEME + 1:
    case IDM_CONV_SCHEME + 2:
        g_layoutIdx = id - IDM_CONV_SCHEME;
        SaveConvertConfig();
        UpdateStatus();
        break;

    case IDM_HELP_ABOUT: ShowAbout(); break;
    default: break;
    }
}

/* ============================================================
 * 主窗口
 * ============================================================ */
static LRESULT CALLBACK MainWndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam) {
    switch (msg) {
    case WM_CREATE: {
        LOGFONTW lf;
        g_hMain = hwnd;
        ZeroMemory(&lf, sizeof(lf));
        lf.lfHeight = -16;
        lf.lfWeight = FW_NORMAL;
        lf.lfCharSet = DEFAULT_CHARSET;
        lf.lfQuality = CLEARTYPE_QUALITY;
        lstrcpyW(lf.lfFaceName, L"Microsoft YaHei");
        g_font = CreateFontIndirectW(&lf);
        g_bgBrush = CreateSolidBrush(RGB(246, 247, 249));
        CreateChildren(hwnd);
        RefreshTitle();
        DragAcceptFiles(hwnd, TRUE);       /* 允许把文件拖进窗口直接导入 */
        /* 本程序若以管理员运行，资源管理器（普通权限）的拖放会被 UIPI 拦掉，
         * 收不到 WM_DROPFILES —— 这三个消息必须显式放行。 */
        ChangeWindowMessageFilterEx(hwnd, WM_DROPFILES, MSGFLT_ALLOW, nullptr);
        ChangeWindowMessageFilterEx(hwnd, WM_COPYGLOBALDATA, MSGFLT_ALLOW, nullptr);
        ChangeWindowMessageFilterEx(hwnd, WM_COPYDATA, MSGFLT_ALLOW, nullptr);
        return 0;
    }

    case WM_COMMAND: {
        /* 【先按控件 id 分派，再按通知码判断】—— 不能先看 HIWORD：
         * CBN_SELCHANGE == 1，和"按钮单击/菜单"的 HIWORD == 0 撞不上，
         * 但以前写成 HIWORD==0||1 就会把切下拉当成按钮命令、把应用吞掉。 */
        const int id = LOWORD(wParam);
        const int code = HIWORD(wParam);

        if (id == ID_CM_KIND) {
            if (code == CBN_SELCHANGE) {
                const int combo = static_cast<int>(SendMessageW(g_cmKind, CB_GETCURSEL, 0, 0));
                const bool isKey = (combo == 0 || combo == 1);
                if (g_selRow >= 0 && g_selRow < static_cast<int>(g_groups.size()) &&
                    g_events[g_groups[g_selRow].start].noteIdx < 0) {
                    EnableWindow(g_edKey, isKey);
                    EnableWindow(g_btnCap, isKey);
                    if (!isKey) SetWindowTextW(g_edKey, L"-");
                }
                ApplyPanel();               /* 切下拉也算"改完即生效" */
            }
            return 0;
        }
        if (id == ID_ED_INT || id == ID_ED_KEY) {
            if (code == EN_KILLFOCUS) ApplyPanel();   /* 点到别处 = 应用 */
            return 0;
        }
        if (code == 0) {                    /* 工具栏按钮（BN_CLICKED）与菜单项都是 0 */
            RunCommand(id);
        }
        return 0;
    }

    case WM_NOTIFY: {
        NMHDR* nm = reinterpret_cast<NMHDR*>(lParam);
        if (nm && nm->idFrom == ID_LIST && !g_refreshing) {
            if (nm->code == LVN_ITEMCHANGED) {
                const NMLISTVIEW* nv = reinterpret_cast<const NMLISTVIEW*>(lParam);
                /* 只在"从没选中变成选中"时读一次，绝不在这里重建列表 */
                if (nv->iItem >= 0 && (nv->uNewState & LVIS_SELECTED) && !(nv->uOldState & LVIS_SELECTED)) {
                    g_selRow = nv->iItem;
                    LoadPanel();
                    UpdateButtons();
                }
            }
        }
        return 0;
    }

    case WM_INITMENUPOPUP: {
        HMENU pop = reinterpret_cast<HMENU>(wParam);
        const bool idle = !g_recording;
        const bool hasSel = (g_selRow >= 0 && g_selRow < static_cast<int>(g_groups.size()));
        if (pop == g_hMenuFile) {
            EnableMenuItem(pop, IDM_FILE_SAVE,   (idle && !g_events.empty()) ? MF_ENABLED : MF_GRAYED);
            EnableMenuItem(pop, IDM_FILE_SAVEAS, (idle && !g_events.empty()) ? MF_ENABLED : MF_GRAYED);
        } else if (pop == g_hMenuEdit) {
            EnableMenuItem(pop, IDM_EDIT_UNDO, (idle && !g_undo.empty()) ? MF_ENABLED : MF_GRAYED);
            EnableMenuItem(pop, IDM_EDIT_REDO, (idle && !g_redo.empty()) ? MF_ENABLED : MF_GRAYED);
            EnableMenuItem(pop, IDM_EDIT_DEL,  (idle && hasSel) ? MF_ENABLED : MF_GRAYED);
            EnableMenuItem(pop, IDM_EDIT_INS,  (idle && hasSel) ? MF_ENABLED : MF_GRAYED);
            EnableMenuItem(pop, IDM_EDIT_UP,   (idle && hasSel) ? MF_ENABLED : MF_GRAYED);
            EnableMenuItem(pop, IDM_EDIT_DOWN, (idle && hasSel) ? MF_ENABLED : MF_GRAYED);
        } else if (pop == g_hMenuConv) {
            const bool hasData = (idle && !g_events.empty());
            EnableMenuItem(pop, IDM_CONV_KEY2NOTE, hasData ? MF_ENABLED : MF_GRAYED);
            EnableMenuItem(pop, IDM_CONV_NOTE2KEY, hasData ? MF_ENABLED : MF_GRAYED);
        } else if (pop == g_hMenuScheme) {
            int k;
            for (k = 0; k < 3; ++k) {
                CheckMenuItem(pop, static_cast<UINT>(IDM_CONV_SCHEME + k),
                              MF_BYCOMMAND | (g_layoutIdx == k ? MF_CHECKED : MF_UNCHECKED));
            }
            /* 自定义：有捕获过就打个勾，方便看出当前用的是不是它 */
            if (g_layoutIdx == 3) {
                CheckMenuItem(pop, IDM_CONV_CAPTURE, MF_BYCOMMAND | MF_CHECKED);
            } else {
                CheckMenuItem(pop, IDM_CONV_CAPTURE, MF_BYCOMMAND | MF_UNCHECKED);
            }
        }
        return 0;
    }

    case WM_DROPFILES: {
        HDROP drop = reinterpret_cast<HDROP>(wParam);
        wchar_t path[MAX_PATH] = L"";
        const UINT got = DragQueryFileW(drop, 0, path, MAX_PATH);
        DragFinish(drop);
        if (got > 0 && !g_recording) ImportMacro(path);
        return 0;
    }

    case WM_TIMER:
        if (wParam == ID_TIMER_DRAIN) DrainQueue();
        else if (wParam == ID_TIMER_CAP) PollKeyCapture();
        return 0;

    case WM_APP_EVENT:
        return 0;

    case WM_APP_HOOKERR:
        StopRecording();
        MessageBoxW(hwnd, L"安装全局钩子失败（可能被杀软拦截）。", L"错误", MB_OK | MB_ICONERROR);
        return 0;

    case WM_CTLCOLORSTATIC:
        SetBkColor(reinterpret_cast<HDC>(wParam), RGB(246, 247, 249));
        return reinterpret_cast<LRESULT>(g_bgBrush);

    case WM_CLOSE:
        StopRecording();
        if (g_dirty && !g_events.empty()) {
            const int r = MessageBoxW(hwnd, L"有未保存的修改，要保存吗？", L"宏编辑器",
                                      MB_YESNOCANCEL | MB_ICONQUESTION);
            if (r == IDCANCEL) return 0;
            if (r == IDYES && !DoSave()) return 0;
        }
        DestroyWindow(hwnd);
        return 0;

    case WM_DESTROY:
        if (g_font) { DeleteObject(g_font); g_font = nullptr; }
        if (g_bgBrush) { DeleteObject(g_bgBrush); g_bgBrush = nullptr; }
        if (g_hAccel) { DestroyAcceleratorTable(g_hAccel); g_hAccel = nullptr; }
        PostQuitMessage(0);
        return 0;

    default: break;
    }
    return DefWindowProcW(hwnd, msg, wParam, lParam);
}

/* ============================================================
 * 键盘快捷键（普通消息循环处理 —— 只有本程序在前台才生效）
 * ============================================================ */
static bool FocusIsEdit() {
    wchar_t cls[32] = { 0 };
    HWND focus = GetFocus();
    if (!focus) return false;
    GetClassNameW(focus, cls, 32);
    return _wcsicmp(cls, L"Edit") == 0;
}

static bool HandleShortcut(MSG* msg) {
    bool ctrl, alt;
    HWND focus;

    if (!g_hMain) return false;
    if (msg->message != WM_KEYDOWN && msg->message != WM_SYSKEYDOWN) return false;
    /* 只有本程序在前台才响应：后台按 Ctrl+Z 不会动到别的软件 */
    if (GetForegroundWindow() != g_hMain) return false;

    ctrl = (GetKeyState(VK_CONTROL) & 0x8000) != 0;
    alt = (GetKeyState(VK_MENU) & 0x8000) != 0;
    focus = GetFocus();

    /* 回车 = 在"间隔 / 键"里改完立刻应用 */
    if (msg->wParam == VK_RETURN && (focus == g_edInt || focus == g_edKey)) {
        ApplyPanel();
        return true;
    }

    if (g_recording) return false;          /* 录制中不给改数据 */

    /* Ctrl+Z / Ctrl+Y：焦点在编辑框里时让编辑框自己撤销文字，不抢 */
    if (ctrl && !alt && msg->wParam == 'Z') {
        if (FocusIsEdit()) return false;
        DoUndo();
        return true;
    }
    if (ctrl && !alt && msg->wParam == 'Y') {
        if (FocusIsEdit()) return false;
        DoRedo();
        return true;
    }
    /* Del / Ins：只在列表或主窗口上有焦点时生效，避免打字时误删条目 */
    if (!ctrl && !alt && (msg->wParam == VK_DELETE || msg->wParam == VK_INSERT)) {
        if (focus != g_hList && focus != g_hMain) return false;
        if (msg->wParam == VK_DELETE) CmdDelete(); else CmdInsert();
        return true;
    }
    /* Alt+↑ / Alt+↓ */
    if (alt && !ctrl && (msg->wParam == VK_UP || msg->wParam == VK_DOWN)) {
        if (FocusIsEdit()) return false;
        if (msg->wParam == VK_UP) CmdUp(); else CmdDown();
        return true;
    }
    return false;
}

int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrev, LPSTR cmdLine, int show) {
    INITCOMMONCONTROLSEX icc;
    WNDCLASSEXW wc;
    HWND hwnd;
    MSG msg;
    LARGE_INTEGER freq;
    HMENU hMenu;
    ACCEL acc[4];

    (void)hPrev;
    (void)cmdLine;

    icc.dwSize = sizeof(icc);
    icc.dwICC = ICC_LISTVIEW_CLASSES | ICC_STANDARD_CLASSES;
    InitCommonControlsEx(&icc);

    QueryPerformanceFrequency(&freq);
    g_qpcFreq = static_cast<double>(freq.QuadPart);

    LoadConvertConfig();          /* 上次选的键位方案 / 自定义键位 */

    ZeroMemory(&wc, sizeof(wc));
    wc.cbSize = sizeof(wc);
    wc.lpfnWndProc = MainWndProc;
    wc.hInstance = hInstance;
    wc.hCursor = LoadCursorW(nullptr, (LPCWSTR)IDC_ARROW);
    wc.hbrBackground = CreateSolidBrush(RGB(246, 247, 249));
    wc.lpszClassName = L"MacroEditorWnd";
    wc.hIcon = LoadIconW(nullptr, (LPCWSTR)IDI_APPLICATION);
    if (!RegisterClassExW(&wc)) return 0;

    hMenu = BuildMenuBar();

    /* 高度 600：多出来的 20px 是给菜单栏占的，保证状态栏不被裁掉 */
    hwnd = CreateWindowExW(0, L"MacroEditorWnd", APP_TITLE,
                           WS_OVERLAPPED | WS_CAPTION | WS_SYSMENU | WS_MINIMIZEBOX,
                           CW_USEDEFAULT, CW_USEDEFAULT, 800, 600,
                           nullptr, hMenu, hInstance, nullptr);
    if (!hwnd) return 0;

    /* 只给「文件」菜单的三项配加速键；Ctrl+Z / Ctrl+Y / Del / Ins / Alt+↑↓
     * 放在消息循环里处理（要判断前台，也要避开编辑框）。 */
    ZeroMemory(acc, sizeof(acc));
    acc[0].fVirt = FVIRTKEY | FCONTROL | FSHIFT; acc[0].key = 'S'; acc[0].cmd = IDM_FILE_SAVEAS;
    acc[1].fVirt = FVIRTKEY | FCONTROL;          acc[1].key = 'S'; acc[1].cmd = IDM_FILE_SAVE;
    acc[2].fVirt = FVIRTKEY | FCONTROL;          acc[2].key = 'O'; acc[2].cmd = IDM_FILE_IMPORT;
    acc[3].fVirt = FVIRTKEY | FCONTROL;          acc[3].key = 'T'; acc[3].cmd = IDM_CONV_DIALOG;
    g_hAccel = CreateAcceleratorTableW(acc, 4);

    ShowWindow(hwnd, show);
    UpdateWindow(hwnd);

    while (GetMessageW(&msg, nullptr, 0, 0) > 0) {
        if (g_hAccel && TranslateAcceleratorW(hwnd, g_hAccel, &msg)) continue;
        if (HandleShortcut(&msg)) continue;
        TranslateMessage(&msg);
        DispatchMessageW(&msg);
    }
    return static_cast<int>(msg.wParam);
}
