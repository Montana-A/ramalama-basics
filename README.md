# Exploring RamaLama Basics

## Installation

Install on Fedora:

```bash
sudo dnf install ramalama
```

**Output:**
![installation](img/installation.png)

## Version Check

Display the installed RamaLama version:

```bash
ramalama version
```

**Output:**
![version](img/version.png)

---

## Pull and Run Models

### Model: [granite3.1-moe:3b](https://ollama.com/library/granite3.1-moe)
### Registry: [Ollama](https://ollama.com/library)

#### Default Options

```bash
ramalama run granite3.1-moe:3b
```

**Output:**
![granite-moe-prompt](img/granite-moe-prompt.png)

**Prompt:** What are the Four Foundations of the Fedora project?

**Response:**

```
The Four Foundations of the Fedora Project, also known as the "Fedora Way," are a set of principles that guide the development, release, and community structure of the Fedora Linux distribution. They were first introduced in 2004 by the Fedora Project's Release Engineering team to ensure consistency, stability, and a high-quality user experience across all its releases. Here are the four foundations:

1. **Freedom and Openness**: This foundation emphasizes the importance of providing users with the freedom to use, study, modify, and distribute the software. Fedora encourages community contributions to the source code, ensuring transparency and openness in its development process.

2. **Quality**: Fedora strives to maintain high-quality software through rigorous testing and continuous integration. The project uses tools like GNOME Continuous Integration (GCI) and Fedora Infrastructure to automate testing and ensure that all software components meet the necessary standards.

3. **Consistency**: Fedora aims to provide a consistent user experience across all its releases. This involves maintaining a stable branch (usually the latest Long-Term Support (LTS) release) and a rolling release channel (like Rawhide). The community follows a predefined release schedule, and stability is prioritized in the LTS releases.

4. **Agility**: Fedora encourages a flexible and responsive development process. This means that the community can quickly adapt to new technologies, user feedback, and changing requirements. The project uses agile methodologies like Scrum and Kanban to facilitate this process.

These four foundations work together to create a well-structured, high-quality, and user-friendly Linux distribution that continuously evolves to meet the needs of its community. They foster a collaborative environment where developers, designers, and users can work together to produce the best possible software for the world's best operating system.
```

### Observations

The model went on a full spiritual journey :joy:. It gave wrong answers and not only that, it invented an entirely new philosophy for the Fedora Project. "Agility with Scrum and Kanban", "GNOME Continuous Integration", "Release Engineering team in 2004".

The real Four Foundations are Freedom, Friends, Features, and First, not a single one of which showed up in that response.

#### Using `--temp` Option

To reduce the hallucination, I'll try to set the temperature to 0 so it can reduce randomness:

```bash
ramalama run --temp 0 granite3.1-moe:3b
```

**Output:**
![granite-moe-prompt-temp](img/granite-moe-prompt-temp.png)

**Prompt:** What are the Four Foundations of the Fedora project?

**Response:**

```
The Four Foundations of the Fedora Project, also known as the "Fedora Core" or "FC" series, represent the core components and principles that guide the development and release of the Fedora operating system. These foundations are:

1. **Free Software**: Fedora is built on the principle of free software, which means that the source code is freely available for anyone to use, modify, and distribute. This aligns with the GNU General Public License (GPL) and other free software licenses.

2. **Open Source**: While not explicitly stated in the name, Fedora is an open-source project. This means that the source code is openly available, and the development process is transparent and collaborative.

3. **Innovation and Cutting-Edge Technology**: Fedora is known for its commitment to innovation and the use of the latest technologies. It often includes early adopter versions of new software, libraries, and tools, providing users with the opportunity to test and experiment with emerging technologies before they become mainstream.

4. **Community-Driven Development**: Fedora is a community-driven project, with a strong emphasis on collaboration and involvement from a global community of developers, contributors, and users. The project's success is largely attributed to the active participation of its community members, who contribute to the development, testing, and documentation of the software.

These foundations collectively shape the Fedora project's approach to software development, ensuring that it remains at the forefront of technology while upholding the principles of free software and open source.
```

### Observations

Setting `--temp 0` made the model more deterministic, but it didn't fix the hallucination. It seems the model just has really limited training on this topic and tuning won't improve that.

---

### Model: [llama3.1:8b](https://ollama.com/library/llama3.1:8b)
### Registry: [Ollama](https://ollama.com/library)

#### Default Options

```bash
ramalama run llama3.1:8b 
```

**Output:**
[llama3-1-8b_terminal_capture_file](captures/llama3-1-8b_error.txt)

Pulling the model was successful, but running it raised an issue. Based on the output, the model requires significantly more memory than my machine can provide. The logs show it requires 16GB of RAM for the KV cache, which is well above the available resources on my 10GB memory VM. As seen on L145 of the [llama3-1-8b_terminal_capture_file](captures/llama3-1-8b_error.txt):

```
llama_kv_cache:        CPU KV buffer size = 16384.00 MiB
```

This is because the model defaults to `131072` tokens when the `-c` flag isn't passed, as seen on L39 of the [llama3-1-8b_terminal_capture_file](captures/llama3-1-8b_error.txt):

```
llama_model_loader: - kv  10:                       llama.context_length u32              = 131072
```

Using the [KV Cache Size Calculator](https://lmcache.ai/kv_cache_calculator.html) to confirm, `llama3.1:8b` at `131072` tokens requires 16GB of cache allocation. Calculating for 2GB instead gives a context size of `16384`. Passing that value via the `--ctx-size` or `-c` flag got the model running:

```bash
ramalama run -c 16384 llama3.1:8b
```

**Output:**
![llama3-1-8b-prompt](img/llama3-1-8b-prompt.png)

**Prompt:** What are the Four Foundations of the Fedora project?

**Response:**

```
The Four Foundations of the Fedora project are:

1. **Freedom**: Fedora is committed to preserving and advancing software freedom. This includes promoting free and open-source software (FOSS), respecting users' freedom to run, modify, and distribute software as they see fit.

2. **Friends**: Fedora is built and maintained by a community of contributors who work together to create a high-quality distribution. This foundation emphasizes the importance of collaboration, communication, and camaraderie among developers, users, and other stakeholders.

3. **Features**: Fedora is designed to showcase the latest and greatest in free and open-source software. This foundation focuses on providing a distribution that is cutting-edge, innovative, and feature-rich.

4. **First**: Fedora is released frequently (typically every 6 months) to provide users with the latest software and updates. This foundation prioritizes speed and agility in the development cycle, allowing Fedora to stay ahead of the curve in the rapidly evolving world of open-source software.
```

### Observations

Unlike `granite3.1-moe:3b`, `llama3.1:8b` nailed it. All four foundations Freedom, Friends, Features, and First correctly identified, with accurate descriptions for each. 

---

### Model: [Mistral-7B-Instruct-v0.3](https://huggingface.co/mistralai/Mistral-7B-Instruct-v0.3)
### Registry: [HuggingFace](https://huggingface.co/)

#### Default Options

```bash
ramalama run huggingface://mistralai/Mistral-7B-Instruct-v0.3
```

**Output:**
![mistral-pull-run](img/mistral-run.png)

Pulling was successful, but running raised an issue. The major pointer from the output is:

```
gguf_init_from_file_impl: failed to read magic
llama_model_load: error loading model: llama_model_loader: failed to load model from /mnt/models
```

After some searching, this [GitHub issue](https://github.com/containers/ramalama/issues/2420) suggests that some newer models are not compatible with `llama.cpp`, and that using a pre-converted GGUF version would be more compatible. Switching to `MaziyarPanahi/Mistral-7B-Instruct-v0.3-GGUF` resolved the issue:

```bash
ramalama run huggingface://MaziyarPanahi/Mistral-7B-Instruct-v0.3-GGUF
```

**Output:**
![mistral-prompt](img/mistral-prompt.png)

**Prompt:** What are the Four Foundations of the Fedora project?

**Response:**

```
 The Four Foundations of the Fedora project are:

1. Infinity,
2. Freedom,
3. Intrinsic Skew-Intrinsic,
4. Intrinsic Skew-Intrinsic Skew.

These foundations are part of the Fedora Project's philosophy and are not actual concrete foundations in the sense that they are not physical entities that can be found on the ground. Instead, they represent the principles and values that the Fedora Project stands for.

1. Infinity - The Infinity foundation represents the belief in endless possibilities. It's about breaking the boundaries and pushing the limits. Fedora encourages the use of new and unknown technologies to achieve this.

2. Freedom - The Freedom foundation is about the freedom of software. Open-source software, freedom to use, modify, and distribute software without restrictions. This allows for the rapid development and improvement of software, as well as the ability to create new applications and tools.

3. Intrinsic Skew - Intrinsic Skew represents the principle of creating a balanced, sustainable, and efficient environment. This means that Fedora is designed to minimize resource consumption and maximize efficiency.

4. Intrinsic Skew-Intrinsic Skew - The Intrinsic Skew foundation is about the balance between the two other foundations. It's about ensuring that the freedom and infinity foundations are not left unchecked, but rather balanced, providing a sustainable, efficient, and secure environment. This is achieved through careful design, collaboration, and community management.

These four foundations represent the core principles of the Fedora Project and are essential for the project's success.
```

### Observations

This one went to a completely different dimension :joy:. "Intrinsic Skew-Intrinsic Skew" showed up twice as a Foundation, which isn't even a real concept. It did stumble onto **Freedom**, but that's one out of four, and it somehow still managed to wrap a completely fabricated answer in confident, philosophical language.

#### Using `--temp` Option

To reduce the hallucination, I'll try to set the temperature to 0 so it can reduce randomness:

```bash
ramalama run --temp 0 huggingface://MaziyarPanahi/Mistral-7B-Instruct-v0.3-GGUF
```

**Output:**
![mistral-prompt-temp](img/mistral-prompt-temp.png)

**Prompt:** What are the Four Foundations of the Fedora project?

**Response:**

```
The Four Foundations of the Fedora project are:

1. Inventing: The Fedora project is all about inventing new technologies and improving existing ones.
2. Free software: The Fedora project is free to use, modify, and distribute.
3. Documentation: The Fedora project has a strong emphasis on documentation, making it easier for others to use and contribute to the project.
4. Community: The Fedora project has a strong community of contributors who are committed to the project's success.

These foundations are essential for the Fedora project to thrive and continue to be a successful open-source project.
```

### Observations

Setting `--temp 0` removed the "Intrinsic Skew" hallucinations, but the model still didin't get the foundations right.
