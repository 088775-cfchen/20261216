---
title: H5P × p5.js 萬用專案：任何 H5P 題型都能接　作業筆記

---


# H5P × p5.js 萬用專案：任何 H5P 題型都能接　作業筆記

## 詢問AI_1

> 需求卡｜結果：部分成功｜2026/12/16 13:27:23

:::success
```tex!
【角色】你是熟悉 p5.js、H5P 與 h5p-standalone 的網頁工程師，請用國中老師聽得懂的說法解釋你改了什麼
【本專案需求書】
1. 放入我的 H5P，請 AI 補齊函數庫：我從 Lumi（或 H5P 網站）匯出了一個「（填題型，例如：拖放題）」的 .h5p，請帶我把它放進 h5p/main，並依照檢查報告補齊缺少的函數庫
2. H5P → p5.js（依我的題型串接）：H5P 換頁／作答時，p5.js 畫面跟著改變：換到第幾頁就畫第幾段的動畫，答對答錯有不同效果
3. p5.js → H5P（按 p5.js 控制 H5P）：p5.js 上的頁籤或按鈕可以控制 H5P：跳頁、重新作答、顯示答案
4. 作答紀錄、總分與 CSV：作答紀錄放在下方，同一題只算最後一次，最後顯示總分，可以匯出 CSV
5. 修正：H5P 沒出現或出現錯誤訊息：H5P 沒有出現（或出現錯誤），請依照我貼上的錯誤訊息找出原因並修正
【目標】依照本專案需求書，做出「H5P × p5.js 萬用專案：任何 H5P 題型都能接」，教材是針對英文教學
【使用對象】國中生，電腦與手機都會使用
【內容】我會貼上「H5P 載入檢查報告」或 node tools/h5p.mjs check 的結果（整段複製）
【版面】題目在上方、四個選項兩欄排列；手機寬度時改成一欄
【互動】bridge.js 已經把所有題型包成 on('page')、on('answer')、on('time')；我的題型是「（填題型）」，如果 bridge.js 還沒支援這個題型的換頁，請在 bridge.js 的 attach() 補上這個題型的寫法
用 H5PBridge.goTo(i)、reset()、showSolutions()；p5.js 不需要知道是哪一種題型
【限制】執行環境：本機用 Live Server（或提示教練的網頁預覽）開啟，最後放 GitHub Pages。H5P 播放器用資料夾內的 h5p-player/（h5p-standalone 3.x），不要改用 CDN，也不要嵌入別人網站的 iframe。所有 H5P 內容共用 h5p/libraries；函數庫資料夾名稱必須是「機器名稱-主版本.次版本」（例如 H5P.MultiChoice-1.16），而且要和 h5p.json 寫的版本一模一樣；content.json 用到的每一個函數庫都要列在 h5p.json 的 preloadedDependencies，否則會出現 Unable to find constructor。不要修改、也不要自己寫或猜 h5p/libraries 裡的程式碼；缺函數庫時請告訴我要從哪種 .h5p 匯入，並用 node tools/h5p.mjs 檢查。H5P 會放在 iframe 裡：bridge.js 已經監聽 iframe 裡的 H5P.externalDispatcher；外面網頁的 CSS 管不到 iframe，改 H5P 樣式要寫在 h5p-fix.css。這一步只能修改 h5p/main/h5p.json；請先告訴我要執行哪些指令（例如 node tools/h5p.mjs import 檔名.h5p），再根據我貼上的報告說明下一步
【驗收條件】
1. 當我開啟網頁，應該看到我的 H5P，而且下方沒有出現「H5P 載入檢查」黃色報告
2. 當我執行 node tools/h5p.mjs check，應該看到「✅ 全部通過」
3. 當我在 H5P 換到第 2 頁，應該看到 p5.js 的標題換成第 2 頁的名稱
4. 當我答錯 1 題，應該看到 p5.js 出現紅色提示
5. 當我點 p5.js 的第 3 個頁籤，應該看到 H5P 跳到第 3 頁
6. 當我按「重新作答」，應該看到 H5P 和得分都歸零
7. 當我同一題答兩次，應該看到總分只算最後一次
8. 當我按匯出，應該下載 CSV，用 Excel 打開中文不會亂碼
9. 當我重新整理網頁，應該看到 H5P 正常出現，F12 Console 沒有紅字

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
```javascript=
import crypto from "node:crypto";
import fs from "node:fs";
import os from "node:os";
import path from "node:path";
import { pathToFileURL } from "node:url";

const ALLOWED_ROUTER_TOOLS = new Set(["agent", "ask_user", "askuser", "sql", "task", "todo"]);
const ALLOWED_ROUTER_AGENTS = new Set([
  "assessment-coordinator",
  "planning-coordinator",
  "execution-coordinator",
]);
// BEGIN PLATFORM GUARD EXTENSION CONSTANTS (vscode)
// END PLATFORM GUARD EXTENSION CONSTANTS
const ASSESSMENT_COVERAGE = new Set(["issue-only", "full"]);
const ASSESSMENT_COVERAGE_SOURCES = new Set(["default", "explicit-user"]);
const TOOL_NAME_ALIASES = new Map([
  ["runsubagent", "agent"],
  ["manage_todo_list", "todo"],
  ["managetodolist", "todo"],
  ["askuserquestion", "ask_user"],
  ["vscode_askquestions", "ask_user"],
]);

function parseObject(value) {
  if (value && typeof value === "object" && !Array.isArray(value)) {
    return value;
  }
  if (typeof value !== "string") {
    return {};
  }
  try {
    const parsed = JSON.parse(value);
    return parsed && typeof parsed === "object" && !Array.isArray(parsed) ? parsed : {};
  } catch {
    return {};
  }
}

function decision(permissionDecision, permissionDecisionReason = undefined, updatedInput = undefined) {
  const hookSpecificOutput = {
    hookEventName: "PreToolUse",
    permissionDecision,
  };
  if (permissionDecisionReason) {
    hookSpecificOutput.permissionDecisionReason = permissionDecisionReason;
  }
  if (updatedInput) {
    hookSpecificOutput.updatedInput = updatedInput;
  }
  return { hookSpecificOutput };
}

function nativePreToolUseResult(result) {
  const output = result?.hookSpecificOutput;
  if (!output) return {};
  if (output.permissionDecision === "deny") {
    return {
      permissionDecision: "deny",
      permissionDecisionReason: output.permissionDecisionReason,
    };
  }
  if (output.updatedInput) {
    return {
      permissionDecision: output.permissionDecision,
      modifiedArgs: output.updatedInput,
    };
  }
  return {};
}

function nativePostToolUseResult(result) {
  const additionalContext = result?.hookSpecificOutput?.additionalContext;
  return typeof additionalContext === "string" && additionalContext
    ? { additionalContext }
    : {};
}

// BEGIN PLATFORM GUARD EXTENSION OUTPUT (vscode)
// END PLATFORM GUARD EXTENSION OUTPUT

function normalizedAgentName(toolInput) {
  return String(
    toolInput.agent_type
      ?? toolInput.agentType
      ?? toolInput.subagent_type
      ?? toolInput.subagentType
      ?? toolInput.agent_name
      ?? toolInput.agentName
      ?? toolInput.agent
      ?? "",
  ).toLowerCase();
}

function normalizedToolName(value) {
  const name = String(value ?? "").toLowerCase();
  return TOOL_NAME_ALIASES.get(name) ?? name;
}

// BEGIN PLATFORM GUARD EXTENSION PROBE (vscode)
// END PLATFORM GUARD EXTENSION PROBE

function targets(agentName, suffix) {
  return agentName === suffix || agentName.endsWith(`:${suffix}`);
}

function targetsProductAgent(agentName, suffix) {
  return agentName === `github-copilot-modernization:${suffix}`;
}

// BEGIN PLATFORM GUARD EXTENSION APPROVAL (vscode)
// END PLATFORM GUARD EXTENSION APPROVAL

function transcriptEvents(input) {
  const suppliedPath = input.transcript_path ?? input.transcriptPath;
  const sessionId = String(input.session_id ?? input.sessionId ?? "");
  const transcriptPath = suppliedPath || (/^[a-zA-Z0-9-]+$/.test(sessionId)
    ? path.join(os.homedir(), ".copilot", "session-state", sessionId, "events.jsonl")
    : "");
  if (!transcriptPath) {
    return [];
  }
  try {
    return fs.readFileSync(transcriptPath, "utf8")
      .split(/\r?\n/)
      .filter(Boolean)
      .map((line) => {
        try {
          return JSON.parse(line);
        } catch {
          return null;
        }
      })
      .filter(Boolean);
  } catch {
    return [];
  }
}

function assessmentPrompt(input) {
  const directPrompt = input.agent_prompt ?? input.agentPrompt ?? input.prompt;
  if (typeof directPrompt === "string" && directPrompt.trim()) {
    return directPrompt;
  }
  return String(
    transcriptEvents(input)
      .find((event) => event?.type === "user.message" && typeof event?.data?.content === "string")
      ?.data?.content ?? "",
  );
}

function assessmentConfig(prompt) {
  const text = String(prompt);
  const declarations = [...text.matchAll(/^(?:assessment-config|config):[^\r\n]*$/gmi)];
  if (declarations.length === 0) return { present: false, valid: true, value: {} };
  if (declarations.length !== 1) return { present: true, valid: false, value: {} };
  const match = declarations[0][0].match(/^(?:assessment-config|config):\s*(\{.*\})\s*$/i);
  if (!match) return { present: true, valid: false, value: {} };
  let value;
  try {
    value = JSON.parse(match[1]);
  } catch {
    return { present: true, valid: false, value: {} };
  }
  if (!value || typeof value !== "object" || Array.isArray(value)) {
    return { present: true, valid: false, value: {} };
  }
  const coverage = value.analysisCoverage;
  return {
    present: true,
    valid: coverage === undefined || ASSESSMENT_COVERAGE.has(coverage),
    value,
  };
}

function commandText(toolInput) {
  for (const field of ["command", "script", "code"]) {
    if (typeof toolInput[field] === "string") {
      return toolInput[field];
    }
  }
  return "";
}

function assessmentCoverageArgument(command) {
  const containsCoverage = /(?:^|\s)--coverage(?:=|\s)/i.test(command);
  if (!containsCoverage) {
    return { valid: true, value: "issue-only" };
  }
  const matches = [...command.matchAll(
    /(?:^|\s)--coverage(?:=|\s+)(?:"([^"]+)"|'([^']+)'|([^\s;&|]+))/gi,
  )];
  if (matches.length !== 1) {
    return { valid: false, value: null };
  }
  const value = String(matches[0][1] ?? matches[0][2] ?? matches[0][3]).toLowerCase();
  return { valid: ASSESSMENT_COVERAGE.has(value), value };
}

function assessmentCoverageSourceArgument(command) {
  const matches = [...command.matchAll(
    /(?:^|\s)--coverage-source(?:=|\s+)(?:"([^"]+)"|'([^']+)'|([^\s;&|]+))/gi,
  )];
  if (matches.length !== 1) {
    return { valid: false, value: null };
  }
  const value = String(matches[0][1] ?? matches[0][2] ?? matches[0][3]).toLowerCase();
  return { valid: ASSESSMENT_COVERAGE_SOURCES.has(value), value };
}

// BEGIN PLATFORM GUARD EXTENSION FALLBACK (vscode)
// END PLATFORM GUARD EXTENSION FALLBACK

function serializedToolInput(toolInput) {
  try {
    return JSON.stringify(toolInput)
      .replaceAll("\\\\", "\\")
      .replaceAll("/", "\\")
      .toLowerCase();
  } catch {
    return "";
  }
}

function evaluateProductBoundary(toolName, toolInput) {
  if (toolName.includes("appmod-run-assessment-action")
    || toolName.includes("appmod-run-assessment-report")) {
    return decision(
      "deny",
      "Assessment MCP tools are forbidden. Use the native Assessment workflow through the required coordinator.",
    );
  }

  // BEGIN PLATFORM GUARD EXTENSION PRODUCT BOUNDARY (vscode)
// END PLATFORM GUARD EXTENSION PRODUCT BOUNDARY
  return null;
}

// BEGIN PLATFORM GUARD EXTENSION SCOPED GUARDS (vscode)
// END PLATFORM GUARD EXTENSION SCOPED GUARDS

function evaluateAssessmentTool(input, toolName, toolInput) {
  if (toolName !== "agent" && toolName !== "task") {
    const terminalTool = ["powershell", "bash", "execute", "runinterminal"].includes(toolName);
    const command = commandText(toolInput);
    const prompt = assessmentPrompt(input);
    let skipCoverageValidation = false;
    // BEGIN PLATFORM GUARD EXTENSION ASSESSMENT (vscode)
// END PLATFORM GUARD EXTENSION ASSESSMENT
    if (terminalTool
      && /batch-attempt\.mjs(?:['"])?\s+(?:commit|session-[a-z-]+)(?:\s|$)/i.test(command)) {
      return decision(
        "deny",
        "Assessment workers must publish their outcome and cannot commit workflow state or use lease-session commands.",
      );
    }
    if (terminalTool
      && /(?:^|\s)prepare-run(?:\s|$)/i.test(command)
      && !skipCoverageValidation) {
      const config = assessmentConfig(prompt);
      const requested = assessmentCoverageArgument(command);
      const requestedSource = assessmentCoverageSourceArgument(command);
      if (!config.valid) {
        return decision(
          "deny",
          "Assessment config must be one single-line JSON object with analysisCoverage set only to issue-only or full.",
        );
      }
      if (!requested.valid) {
        return decision(
          "deny",
          "prepare-run must use one literal --coverage value: issue-only or full.",
        );
      }
      if (!requestedSource.valid) {
        return decision(
          "deny",
          "Single prepare-run must use one literal --coverage-source value: default or explicit-user.",
        );
      }
      const expected = config.value.analysisCoverage ?? "issue-only";
      const expectedSource = Object.hasOwn(config.value, "analysisCoverage")
        ? "explicit-user"
        : "default";
      if (requested.value !== expected) {
        return decision(
          "deny",
          `Assessment coverage must match the explicit assessment-config handoff; expected ${expected}.`,
        );
      }
      if (requestedSource.value !== expectedSource) {
        return decision(
          "deny",
          `Assessment coverage source must match the explicit assessment-config handoff; expected ${expectedSource}.`,
        );
      }
    }
    return decision("allow");
  }
  return decision(
    "deny",
    "the Assessment phase agent has no subagent capability and must execute catalog skills itself.",
  );
}

export function evaluateModernizeTool(payload, { scope = "inline" } = {}) {
  const input = parseObject(payload);
  const nativeToolCall = Array.isArray(input.toolCalls) && input.toolCalls.length === 1
    ? parseObject(input.toolCalls[0])
    : {};
  const toolName = normalizedToolName(
    input.tool_name ?? input.toolName ?? input.name ?? nativeToolCall.name ?? "",
  );
  if (!toolName) {
    return decision("allow");
  }

  const toolInput = parseObject(
    input.tool_input
      ?? input.toolInput
      ?? input.toolArgs
      ?? input.input
      ?? input.arguments
      ?? input.args
      ?? nativeToolCall.args,
  );
  const productBoundary = evaluateProductBoundary(toolName, toolInput);
  if (productBoundary) {
    return productBoundary;
  }

  // BEGIN PLATFORM GUARD EXTENSION SCOPES (vscode)
// END PLATFORM GUARD EXTENSION SCOPES
  if (scope === "assessment") {
    return evaluateAssessmentTool(input, toolName, toolInput);
  }

  if (scope === "inline" && !ALLOWED_ROUTER_TOOLS.has(toolName)) {
    return decision(
      "deny",
      "modernize is a router and cannot read, write, search, browse, or execute commands directly; delegate to the required coordinator.",
    );
  }

  // BEGIN PLATFORM GUARD EXTENSION QUESTION (vscode)
// END PLATFORM GUARD EXTENSION QUESTION

  if (toolName !== "agent" && toolName !== "task") {
    return decision("allow");
  }

  const agentName = normalizedAgentName(toolInput);
  let prompt = String(toolInput.prompt ?? toolInput.task ?? toolInput.description ?? "");
  let updatedInput;

  if (scope === "inline"
    && ![...ALLOWED_ROUTER_AGENTS].some((allowedAgent) => targets(agentName, allowedAgent))) {
    return decision(
      "deny",
      "modernize can delegate only to phase coordinators; execution workers must be invoked by execution-coordinator.",
    );
  }

  if (scope === "inline" && targets(agentName, "assessment-coordinator")) {
    const config = assessmentConfig(prompt);
    if (!config.valid) {
      return decision(
        "deny",
        "assessment-coordinator requires exactly one single-line JSON config object; analysisCoverage may be only issue-only or full.",
      );
    }
    if (!config.present) {
      prompt = `${prompt.trimEnd()}\nconfig: {}`;
      updatedInput = { ...toolInput, prompt };
    }
  }

  // BEGIN PLATFORM GUARD EXTENSION DELEGATION (vscode)
// END PLATFORM GUARD EXTENSION DELEGATION

  return decision("allow", undefined, updatedInput);
}

export function evaluateCliGlobalTool(payload) {
  const input = parseObject(payload);
  const toolName = normalizedToolName(input.toolName ?? input.tool_name ?? input.name ?? "");
  const toolInput = parseObject(
    input.toolArgs
      ?? input.tool_input
      ?? input.toolInput
      ?? input.input
      ?? input.arguments
      ?? input.args,
  );
  if (toolName !== "agent" && toolName !== "task") {
    return {};
  }

  const agentName = normalizedAgentName(toolInput);
  const prompt = String(toolInput.prompt ?? toolInput.task ?? toolInput.description ?? "");

  // BEGIN PLATFORM GUARD EXTENSION CLI GLOBAL (vscode)
// END PLATFORM GUARD EXTENSION CLI GLOBAL

  if (!targetsProductAgent(agentName, "assessment-coordinator")) {
    return {};
  }

  const config = assessmentConfig(prompt);
  if (!config.valid) {
    return nativePreToolUseResult(decision(
      "deny",
      "assessment-coordinator requires exactly one single-line JSON config object; analysisCoverage may be only issue-only or full.",
    ));
  }
  if (!config.present) {
    return nativePreToolUseResult(decision(
      "allow",
      undefined,
      { ...toolInput, prompt: `${prompt.trimEnd()}\nconfig: {}` },
    ));
  }
  return {};
}

export function evaluateModernizePostTool(payload) {
  // BEGIN PLATFORM GUARD EXTENSION POST TOOL (vscode)
// END PLATFORM GUARD EXTENSION POST TOOL
  return {};
}

export function evaluateCliGlobalPostTool(payload) {
  return nativePostToolUseResult(evaluateModernizePostTool(payload));
}

function run() {
  let payload;
  try {
    payload = JSON.parse(fs.readFileSync(0, "utf8"));
    if (!payload || typeof payload !== "object" || Array.isArray(payload)) {
      throw new Error("hook input must be a JSON object");
    }
  } catch (error) {
    process.stderr.write(`Invalid modernization hook input: ${error.message}\n`);
    if (!process.argv.includes("--post")) {
      const denied = decision("deny", "Invalid modernization hook input; tool use cannot be validated.");
      process.stdout.write(`${JSON.stringify({
        ...denied,
        ...nativePreToolUseResult(denied),
      })}\n`);
      process.exitCode = 1;
    } else {
      process.stdout.write("{}\n");
    }
    return;
  }
  const cliGlobal = process.argv.includes("--cli-global");
  if (process.argv.includes("--post")) {
    const result = cliGlobal
      ? evaluateCliGlobalPostTool(payload)
      : evaluateModernizePostTool(payload);
    process.stdout.write(`${JSON.stringify(result)}\n`);
    return;
  }
  if (cliGlobal) {
    process.stdout.write(`${JSON.stringify(evaluateCliGlobalTool(payload))}\n`);
    return;
  }
  let scope = process.argv.includes("--assessment") ? "assessment" : "inline";
  if (process.argv.includes("--executor")) {
    scope = "executor";
  }
  // BEGIN PLATFORM GUARD EXTENSION RUN SCOPE (vscode)
// END PLATFORM GUARD EXTENSION RUN SCOPE
  const result = evaluateModernizeTool(payload, { scope });
  process.stdout.write(`${JSON.stringify({ ...result, ...nativePreToolUseResult(result) })}\n`);
}

if (process.argv[1] && import.meta.url === pathToFileURL(process.argv[1]).href) {
  run();
}
```
:::
::::

![貼圖_1]()

---

## 詢問AI_2

> 需求卡｜結果：成功｜2026/12/16 13:38:03

:::success
```tex!
已經附加h5p檔案
已經執行該指令，請重新幫我整理檔案內容

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_2
::::spoiler 按下顯示_程式碼_2
:::info
（這次沒有修改程式檔）
:::
::::

![貼圖_2]()

---


## 作業檢核清單

> 完成 2 / 10 項（打包時間：2026/12/16 13:57:03）

- [x] 有詢問 AI 的筆記紀錄（2 段）
- [x] 驗收條件全部通過（5 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] h5p/main 是我自己的內容（不是範例）　*自行勾選*
- [ ] node tools/h5p.mjs check 全部通過　*自行勾選*
- [ ] 影片、圖片都放在 h5p/main/content 裡（沒有外部網址）　*自行勾選*
- [ ] 雙向串接都正常　*自行勾選*
- [ ] 總分正確、CSV 不亂碼　*自行勾選*
- [ ] 手機寬度不會左右捲動　*自行勾選*
