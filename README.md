#!/usr/bin/env node
// check-npm-hack.js
// ساده‌ترین راه: dependency tree رو اسکن می‌کنه و نسخه‌های آلوده رو گزارش می‌ده

const { execSync } = require("child_process");

const vulnerable = {
  "chalk": ["5.3.0"],
  "strip-ansi": ["7.1.0"],
  "color-convert": ["2.0.1"],
  "color-name": ["1.1.4"],
  "is-core-module": ["2.13.1"],
  "error-ex": ["1.3.2"],
  "has-ansi": ["5.0.1"]
};

function checkDeps() {
  try {
    const output = execSync("npm ls --all --json", { encoding: "utf8" });
    const tree = JSON.parse(output);

    let found = [];

    function walk(deps) {
      for (let name in deps) {
        const dep = deps[name];
        if (!dep.version) continue;
        if (vulnerable[name] && vulnerable[name].includes(dep.version)) {
          found.push(`${name}@${dep.version}`);
        }
        if (dep.dependencies) {
          walk(dep.dependencies);
        }
      }
    }

    if (tree.dependencies) {
      walk(tree.dependencies);
    }

    if (found.length) {
      console.log("🚨 Vulnerable packages found:");
      found.forEach(p => console.log(" - " + p));
      console.log("\n⚠️  Run `npm install` after overriding safe versions in package.json.");
    } else {
      console.log("✅ No vulnerable packages detected in this project.");
    }
  } catch (err) {
    console.error("Error running npm ls:", err.message);
  }
}

checkDeps();
