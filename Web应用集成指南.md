# 声速测量实验预习问答系统 - Web集成指南

## 概述

这份文档为开发人员提供了如何将"预习问答老师"提示词集成到Web应用或云函数的具体指导。

---

## 一、云函数端实现（后端）

### 1.1 函数签名与输入处理

```javascript
// CloudBase 云函数示例 (Node.js)
const cloud = require('@cloudbase/node-sdk');

// 初始化
const app = cloud.init({
  env: 'your-env-id'
});

// 预习问答云函数
exports.soundSpeedQAHandler = async (event, context) => {
  try {
    const { studentQuestion, conversationHistory = [] } = event;
    
    // 验证输入
    if (!studentQuestion || typeof studentQuestion !== 'string') {
      return {
        code: 400,
        message: '问题不能为空',
        data: null
      };
    }

    // 调用AI模型生成回答
    const response = await generateTeacherResponse(
      studentQuestion,
      conversationHistory
    );

    // 返回结构化响应
    return {
      code: 200,
      message: '成功',
      data: response
    };
  } catch (error) {
    console.error('QA处理错误:', error);
    return {
      code: 500,
      message: '服务异常',
      error: error.message
    };
  }
};

// 核心AI调用函数
async function generateTeacherResponse(question, history) {
  const ai = await app.ai.getAI();
  
  // 构建系统提示词（使用前面的完整提示词）
  const systemPrompt = `你是声速测量实验预习问答老师...[这里粘贴完整的提示词]`;
  
  // 构建对话历史上下文
  const messages = [
    { role: 'system', content: systemPrompt },
    ...history.map(msg => ({
      role: msg.role, // 'user' 或 'assistant'
      content: msg.content
    })),
    { role: 'user', content: question }
  ];

  // 调用模型
  const result = await ai.generateText({
    model: 'hunyuan-2.0-instruct-20251111', // 推荐的模型
    messages: messages,
    temperature: 0.7, // 适度的创意度
    maxTokens: 2000
  });

  // 结构化输出
  return {
    answer: result.text,
    questionCategory: detectCategory(question),
    timestamp: new Date().toISOString(),
    followUpSuggestion: generateFollowUp(question)
  };
}

// 问题分类函数
function detectCategory(question) {
  const conceptKeywords = ['怎样理解', '为什么', '什么是', '原理', '关系'];
  const operationKeywords = ['怎么操作', '如何进行', '步骤', '调节', '测量方法'];
  const calculationKeywords = ['怎么计算', '公式', '数据', '单位', '结果'];

  if (conceptKeywords.some(kw => question.includes(kw))) {
    return 'concept';
  } else if (operationKeywords.some(kw => question.includes(kw))) {
    return 'operation';
  } else if (calculationKeywords.some(kw => question.includes(kw))) {
    return 'calculation';
  }
  return 'mixed';
}

// 生成后续提示
function generateFollowUp(question) {
  return "这个解释清楚了吗？还有其他疑问吗？或者你想深入了解某个知识点？";
}
```

### 1.2 流式回答支持

对于较长的回答，建议使用流式(streaming)模式，提升用户体验：

```javascript
// 流式回答处理
exports.soundSpeedQAStreaming = async (event, context) => {
  const { studentQuestion, conversationHistory = [] } = event;
  
  const ai = await app.ai.getAI();
  const systemPrompt = `你是声速测量实验预习问答老师...`;
  
  const messages = [
    { role: 'system', content: systemPrompt },
    ...conversationHistory,
    { role: 'user', content: studentQuestion }
  ];

  // 设置流式处理的响应头
  context.headers = {
    'Content-Type': 'text/event-stream',
    'Cache-Control': 'no-cache'
  };

  // 流式调用
  const stream = await ai.streamText({
    model: 'hunyuan-2.0-instruct-20251111',
    messages: messages,
    temperature: 0.7
  });

  // 逐段发送客户端
  for await (const chunk of stream) {
    context.sendChunk(chunk.text);
  }
};
```

### 1.3 对话历史管理

```javascript
// 对话记录数据库操作
async function saveConversation(studentId, questions, answers) {
  const db = app.database();
  
  await db.collection('sound_speed_conversations').add({
    student_id: studentId,
    session_id: generateSessionId(),
    messages: questions.map((q, i) => ({
      type: 'q_a_pair',
      question: q,
      answer: answers[i],
      timestamp: new Date()
    })),
    created_at: new Date(),
    updated_at: new Date()
  });
}

// 获取用户的历史记录（用于上下文）
async function getConversationHistory(studentId, limit = 5) {
  const db = app.database();
  
  const result = await db.collection('sound_speed_conversations')
    .where({ student_id: studentId })
    .orderBy('created_at', 'desc')
    .limit(1)
    .get();
  
  if (result.data.length === 0) return [];
  
  // 提取最近的对话记录
  const messages = result.data[0].messages || [];
  return messages.slice(-limit).map(msg => ({
    role: msg.type === 'q_a_pair' ? 'user' : 'assistant',
    content: msg.type === 'q_a_pair' ? msg.question : msg.answer
  }));
}
```

---

## 二、Web前端实现（React示例）

### 2.1 对话组件

```jsx
import React, { useState, useRef, useEffect } from 'react';
import cloud from '@cloudbase/js-sdk';

export function SoundSpeedQA() {
  const [messages, setMessages] = useState([]); // 对话历史
  const [input, setInput] = useState(''); // 输入框内容
  const [loading, setLoading] = useState(false);
  const [questionCategory, setQuestionCategory] = useState(null);
  const messagesEndRef = useRef(null);

  // 初始化CloudBase
  useEffect(() => {
    cloud.init({
      env: 'your-env-id'
    });
  }, []);

  // 自动滚动到底部
  const scrollToBottom = () => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  };

  useEffect(() => {
    scrollToBottom();
  }, [messages]);

  // 提交问题
  const handleSubmit = async (e) => {
    e.preventDefault();
    if (!input.trim()) return;

    // 添加用户消息到对话历史
    const userMessage = { role: 'user', content: input };
    setMessages(prev => [...prev, userMessage]);
    setInput('');
    setLoading(true);

    try {
      // 调用云函数
      const response = await cloud.callFunction({
        name: 'soundSpeedQAHandler',
        data: {
          studentQuestion: input,
          conversationHistory: messages
        }
      });

      if (response.result.code === 200) {
        const { answer, questionCategory: category } = response.result.data;
        
        // 添加助手回应
        setMessages(prev => [...prev, {
          role: 'assistant',
          content: answer,
          category: category
        }]);
        
        setQuestionCategory(category);
      } else {
        // 错误处理
        setMessages(prev => [...prev, {
          role: 'assistant',
          content: '抱歉，服务暂时有问题。请稍后再试。',
          isError: true
        }]);
      }
    } catch (error) {
      console.error('调用失败:', error);
      setMessages(prev => [...prev, {
        role: 'assistant',
        content: '网络连接失败，请检查后重试。',
        isError: true
      }]);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="qa-container">
      <div className="qa-header">
        <h2>声速测量实验预习问答</h2>
        <p>有任何疑问？问我吧！我是你的物理老师。</p>
      </div>

      {/* 对话历史展示 */}
      <div className="qa-messages">
        {messages.map((msg, index) => (
          <div key={index} className={`message ${msg.role}`}>
            <div className="message-avatar">
              {msg.role === 'user' ? '👨‍🎓' : '👨‍🏫'}
            </div>
            <div className="message-content">
              {msg.role === 'assistant' && msg.category && (
                <span className="category-badge">{msg.category}</span>
              )}
              {msg.content}
              {msg.isError && <span className="error-icon">⚠️</span>}
            </div>
          </div>
        ))}
        {loading && (
          <div className="message assistant">
            <div className="message-avatar">👨‍🏫</div>
            <div className="message-content">
              <div className="typing-indicator">
                <span></span><span></span><span></span>
              </div>
            </div>
          </div>
        )}
        <div ref={messagesEndRef} />
      </div>

      {/* 输入框 */}
      <form onSubmit={handleSubmit} className="qa-form">
        <textarea
          value={input}
          onChange={(e) => setInput(e.target.value)}
          placeholder="请输入你的预习问题（例如：为什么需要多次测量？）"
          disabled={loading}
          rows="3"
        />
        <button type="submit" disabled={loading || !input.trim()}>
          {loading ? '思考中...' : '提问'}
        </button>
      </form>

      {/* 提示 */}
      <div className="qa-tips">
        <p>💡 提示：你可以问关于<strong>原理</strong>、<strong>操作</strong>、<strong>计算</strong>方面的问题</p>
      </div>
    </div>
  );
}
```

### 2.2 样式

```css
.qa-container {
  max-width: 900px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0,0,0,0.3);
}

.qa-header {
  background: rgba(255,255,255,0.1);
  padding: 20px;
  text-align: center;
  color: white;
  border-bottom: 1px solid rgba(255,255,255,0.2);
}

.qa-header h2 {
  margin: 0 0 8px 0;
  font-size: 24px;
}

.qa-header p {
  margin: 0;
  font-size: 14px;
  opacity: 0.9;
}

.qa-messages {
  flex: 1;
  overflow-y: auto;
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.message {
  display: flex;
  gap: 12px;
  animation: slideIn 0.3s ease;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.message.user {
  justify-content: flex-end;
}

.message-avatar {
  font-size: 28px;
  min-width: 40px;
  text-align: center;
}

.message-content {
  background: white;
  padding: 12px 16px;
  border-radius: 8px;
  max-width: 70%;
  word-wrap: break-word;
  line-height: 1.6;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.message.assistant .message-content {
  background: rgba(255,255,255,0.95);
}

.message.user .message-content {
  background: #667eea;
  color: white;
}

.category-badge {
  display: inline-block;
  background: #667eea;
  color: white;
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 12px;
  margin-bottom: 8px;
  margin-right: 8px;
}

.category-badge {
  background-color: #667eea;
}

.qa-form {
  padding: 16px;
  border-top: 1px solid rgba(255,255,255,0.2);
  display: flex;
  gap: 8px;
  background: rgba(255,255,255,0.05);
}

.qa-form textarea {
  flex: 1;
  padding: 12px;
  border: 1px solid rgba(255,255,255,0.3);
  border-radius: 6px;
  font-size: 14px;
  font-family: inherit;
  resize: none;
  background: white;
  color: #333;
  transition: border-color 0.3s;
}

.qa-form textarea:focus {
  outline: none;
  border-color: #667eea;
}

.qa-form button {
  padding: 12px 24px;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.3s;
}

.qa-form button:hover:not(:disabled) {
  background: #5568d3;
}

.qa-form button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.typing-indicator {
  display: flex;
  gap: 4px;
}

.typing-indicator span {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #667eea;
  animation: typing 1.4s infinite;
}

.typing-indicator span:nth-child(2) {
  animation-delay: 0.2s;
}

.typing-indicator span:nth-child(3) {
  animation-delay: 0.4s;
}

@keyframes typing {
  0%, 60%, 100% { opacity: 0.5; }
  30% { opacity: 1; }
}

.error-icon {
  margin-left: 8px;
  font-size: 16px;
}

.qa-tips {
  padding: 12px 16px;
  background: rgba(255,255,255,0.1);
  color: white;
  font-size: 12px;
  text-align: center;
  border-top: 1px solid rgba(255,255,255,0.2);
}

.qa-tips p {
  margin: 0;
}
```

---

## 三、系统提示词的集成方式

### 3.1 完整系统提示词（粘贴到云函数）

在上面的 `generateTeacherResponse` 函数中，将以下内容替换 `systemPrompt`：

```javascript
const systemPrompt = `
[这里粘贴 疑问解答老师.md 中的完整提示词内容]

重要补充（运行时指令）：
1. 当前对话学生问题中的关键词是：""
2. 当前识别的问题类别是：""（由系统自动填入）
3. 回答时注意：不要输出JSON，直接使用markdown格式进行回答
4. 如果问题超出声速测量实验范围，客气地说明："这个问题超出了我的专长范围。我专门教声速测量实验。你还有其他与这个实验相关的疑问吗？"
`;
```

### 3.2 动态系统提示词（高级用法）

```javascript
function buildSystemPrompt(category, studentLevel = 'freshman') {
  const basePrompt = `[完整提示词内容...]`;
  
  // 根据问题类别调整指导
  const categoryGuidance = {
    concept: '学生问的是概念类问题。请从现象出发，逐步深入原理。优先使用物理图像而非公式。',
    operation: '学生问的是操作类问题。请明确列出步骤，每步说清为什么这样做。给出常见错误提醒。',
    calculation: '学生问的是计算类问题。请给出推导过程而不仅仅是答案。确保学生理解每个公式。'
  };

  // 根据学年调整难度
  const levelGuidance = {
    freshman: '这是大一学生。保持讲解通俗易懂，避免过度复杂的数学。',
    sophomore: '这是大二学生。可以涉及更深入的物理概念和数学推导。'
  };

  return `${basePrompt}\n\n## 当前对话指导\n${categoryGuidance[category] || ''}\n${levelGuidance[studentLevel]}`;
}
```

---

## 四、部署检查清单

### 前置准备
- [ ] CloudBase环境已创建，获得 Environment ID
- [ ] Node.js 14+ 已安装
- [ ] CloudBase CLI 已安装：`npm install -g @cloudbase/cli`

### 云函数部署
```bash
# 1. 登录CloudBase
tcb login

# 2. 创建函数项目结构
mkdir cloudbase-functions
cd cloudbase-functions
mkdir soundSpeedQA
cd soundSpeedQA

# 3. 创建 package.json
npm init -y

# 4. 安装依赖
npm install @cloudbase/node-sdk

# 5. 复制上面的云函数代码到 index.js

# 6. 部署函数
tcb functions:deploy soundSpeedQA --env your-env-id
```

### 前端部署
```bash
# 1. 创建 React 应用
npx create-react-app sound-speed-qa
cd sound-speed-qa

# 2. 安装 CloudBase SDK
npm install @cloudbase/js-sdk

# 3. 复制上面的 React 组件和样式到项目

# 4. 配置 Environment ID
# 在组件中更新 cloud.init({ env: 'your-env-id' })

# 5. 部署到 CloudBase 云托管
npm run build
tcb hosting:deploy build --env your-env-id
```

---

## 五、常见问题与排查

### Q1: 函数调用超时
**A**: 
- 检查模型响应时间。使用流式处理（streamText）减少等待感
- 增加云函数超时时间：在云函数配置中设置为 30+ 秒

### Q2: 提示词似乎没有生效
**A**:
- 确保系统提示词的标点、换行符完全正确
- 在云函数日志中查看实际发送的提示词内容
- 使用简化版提示词测试，逐步添加内容

### Q3: UI 布局在移动设备上破损
**A**:
- 使用媒体查询调整 `.qa-container` 的宽度
- 在移动设备上设置：`max-width: 100%; max-height: 100vh;`

### Q4: 对话历史太长导致成本增加
**A**:
- 在发送给模型前，只保留最近的 3-5 条对话（通过 `conversationHistory.slice(-3)` 实现）
- 定期清理旧对话记录

---

## 六、性能优化建议

### 缓存热门问题
```javascript
const questionCache = {};

async function getAnswerWithCache(question) {
  // 生成问题的哈希作为缓存key
  const key = hashQuestion(question);
  
  if (questionCache[key]) {
    return questionCache[key];
  }
  
  const answer = await generateTeacherResponse(question, []);
  questionCache[key] = answer;
  
  return answer;
}
```

### 批量问题处理
如果有多个学生同时提问，使用队列机制避免同时调用过多：

```javascript
const queue = [];
const maxConcurrent = 3;

async function processQuestionQueue() {
  while (queue.length > 0 && activeTasks < maxConcurrent) {
    const task = queue.shift();
    activeTasks++;
    
    try {
      const result = await generateTeacherResponse(task.question, task.history);
      task.resolve(result);
    } catch (error) {
      task.reject(error);
    } finally {
      activeTasks--;
    }
  }
}
```

---

## 七、扩展功能想法

### 7.1 智能题库生成
基于学生的提问历史，自动生成针对性的练习题：
```javascript
async function generatePracticeTasks(studentId) {
  const history = await getConversationHistory(studentId);
  const wakePoints = identifyWeakPoints(history);
  
  // 调用另一个云函数生成题目
  const tasks = await cloud.callFunction({
    name: 'generatePracticeTasks',
    data: { weakPoints }
  });
  
  return tasks;
}
```

### 7.2 学生学习仪表板
展示每个学生的学习进度：
- 已掌握的知识点
- 还需加强的方面
- 预习完成度
- 常见错误统计

### 7.3 教师后台管理
让老师能够：
- 查看学生的提问和系统回答
- 编辑/纠正系统的某些回答
- 查看质量不佳的回答并改进提示词
- 导出学生学习数据

---

## 总结

这个完整的实现包括：
✅ 云函数后端（AI调用、对话管理）  
✅ React前端组件（可视化交互）  
✅ 提示词集成（教学逻辑）  
✅ 数据持久化（对话保存）  
✅ 部署指南（上线步骤）  

祝实现顺利！如有问题，可参考CloudBase官方文档或联系技术支持。
