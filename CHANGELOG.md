<!--
SPDX-FileCopyrightText: Copyright (C) 2023 Siemens AG

SPDX-License-Identifier: MIT
-->
# Version History

AI Software Development Kit

Known issues:

-   The setuptools package which was part of a standard Python installation was removed in Python 3.12, it needs to be manually added to the project's requirements if still needed.
-   AI SDK has only been tested on 64-bit platforms. We do not recommend using AI SDK on 32-bit platforms.
-   At the moment Local pipeline runner can not be used on Windows.

## 2.10.0

New features:

-   Enabled Python versions for a `PythonComponent` is **3.12** and **3.13**.
-   Input synchronization is configurable for the pipeline
-   Enable parallel step execution for GPU components
-   Enable step input processing from multiple step outputs

Changed:

-    AI SDK python runner now supports the testing of python components with Python 3.13 version

Security upgrades:

-   Python 3.11.x <= 3.11.15 - Multiple Vulnerabilities - upgraded to 3.11.16
-   Python 3.12.x <= 3.12.13 - Multiple Vulnerabilities - upgraded to 3.12.14
-   Python Package: pip ≤ 26.1.1 - Remote Path Traversal Vulnerability - upgraded to 26.2
-   Python Package: pip ≤ 26.0.1 - Local Data Manipulation Vulnerability - CVE-2026-3219 - upgraded to 26.2
-   Python Package: idna < 3.15 - Remote Regular Expression Denial of Service Vulnerability - GHSA-65pc-fj4g-8rjx - upgraded to 3.18
-   Python Package: urllib3 < 2.7.0 - Multiple Vulnerabilities - GHSA-qccp-gfcp-xxvc, GHSA-mf9v-mfxr-j63j - upgraded to 2.7.0
-   Python Package: requests < 2.33.0 - Local File Inclusion Vulnerability - GHSA-gc5v-m9x4-r6x2 - upgraded to 2.34.2

Fixed issues:

- Extend package vulnerability reporter's request exceptions to handle connection error as well
- AI SDK local runner raises error on missing output value from process_input()
- Enable local pipeline runner to set secret parameters
- AI SDK raises an error when handling the pipeline's README.html on non-UTF-8 windows locales (fixing 'charmap' codec error)

## 2.9.0

New features:

-   GPU enabled Python component can be created.
-   Python components with GPU dependency force parallel steps value to 1. A warning message appears if it was not set to 1 beforehand.
-   Docker Image iai-sdk-python-runner is updated to be aligned with AI Inference Server 2.9.0.
-   Components can be exported individually.
-   Package creation fails with error message if package size is above hard limit (20 GB).
-   LocalPipelineRunner and ComponentRunner check GPU accessibility for a `PythonComponent` if GPU was enabled. Warning messages are generated if neither PyTorch nor TensorFlow are installed with the component, or if they cannot access the GPU.
-   GPU enabled Python component throws error if PyTorch dependency is requested with incompatible CUDA version.
-   GPU enabled Python component throws error if TensorFlow[and-cuda] dependency is requested with incompatible CUDA version.
-   Pipeline.export() now saves the edge package directly, without creating an intermediate pipeline configuration package.
-   Pipeline.export() automatically creates a delta package, if a previous package exists and its size is larger than the threshold (300 MB by default)
-   pipeline.export() compares the previous python environment and creates a lightweight delta automatically if possible.
-   Throw an assertion error instead of warning if user intends to add unsupported data type as component input or output

Security upgrades:

- onnx < 1.21.0 - Remote Path Traversal Vulnerability - GHSA-3r9x-f23j-gc73 - 1.21.0
- pip < 26.0.1 - Remote Path Traversal Vulnerability - 26.0.1
- protobuf < 6.33.5 - Remote Denial of Service Vulnerability - GHSA-7gcm-g887-7 - 6.33.5
- wheel < 0.46.2 - Local Arbitrary Code Execution Vulnerability - GHSA-8rrh-rw8j-w5fx - 0.46.2

## 2.8.0

New features:

-   New connection type `Realtime_Information_Backbone` (RIB) is added to `ConnectionTypeAndPayloadFormat`.
-   The `supported_types` array now contains the numpy types used by RIB connection.
-   Types for pipeline variables now allow array size information in square brackets, such as `DoubleArray[30]`.
-   Connections check for compatible pipeline variable types and topic-based pipeline parameter types. Creating a pipeline variable or topic-based pipeline parameter with a non-supported type throws a warning instead of an error. Pipeline packages with non-supported pipeline variables are still created.
-   A pipeline with RIB connection logs error level messages (but still constructs the pipeline package) if the pipeline variable type is not supported. Array type pipeline variables must be provided with (non-zero) length.
-   Pipeline report files and pipeline execution report files now contain error level log messages.
-   RIB Cycle Time can be set for a pipeline.

Fixed issues:

-   onnx ≤ 1.18.0 - Remote Path Traversal Vulnerability - CVE-2025-51480
-   urllib3 1.0.x < 2.6.0 - Multiple Remote Denial of Service Vulnerabilities - GHSA-gm62-xv2j-4w53, GHSA-2xpw-w6gg-jr37
-   urllib3 1.22 < 2.6.3 - Remote Denial of Service Vulnerability - GHSA-38jv-5279-wg99
-   pip ≤ 25.2 - Remote Symlink Traversal Vulnerability - CVE-2025-8869

## 2.7.0

New features:
-   For GPU runtime components pipeline_config.yml contains warmup and optimization flags.
-   Pipeline parameter types are extended with a new type `Secret`, which can be added to the pipeline with the `add_secret_parameter()` method.
-   Code that deals with ImageSet payloads can be added to a component directory

Fixed issues:

-   Docker Image iai-sdk-python-runner is updated with Python 3.12
-   Python 3.10.x ≤ 3.10.18 - Multiple Vulnerabilities - 3.10.19
-   Python 3.11.x ≤ 3.11.13 - Multiple Vulnerabilities - 3.11.14
-   onnx ≤ 1.18.0 - Remote Path Traversal Vulnerability - CVE-2025-51480
-   pip ≤ 25.2 - Remote Symlink Traversal Vulnerability - CVE-2025-8869
-   protobuf ≤ 6.31.1 - Remote Path Traversal Vulnerability - 6.32.0
-   protobuf 4.x < 4.25.8, 5.x < 5.29.5, 6.x < 6.31.1 - Remote Denial of Service Vulnerability - GHSA-8qvm-5x2c-j2w7
-   tensorflow ≤ 2.18.0 - Multiple Vulnerabilities - CVE-2025-55556, CVE-2025-55559
-   OpenSSL 3.4.x ≤ 3.4.2 - Multiple Vulnerabilities - 3.4.3
-   SQLite ≤ 3.50.1 - Remote Denial of Service Vulnerability - 3.50.2
-   Fixed an issue with character encoding incompatibility in `PipelineRunnerReportWriter` on Windows.
-   Fixed: Duplicated pipeline parameter names can not be added.

## 2.6.0

New features:
-   Enabled Python versions for a `PythonComponent` is **3.11** and **3.12**.
-   `deployment.Component.set_requirements()` has an additional optional parameter `no_deps` (default false), to give the option to download / install Python packages without their dependencies. A warning message appears in the pipeline report file.
-   LocalPipelineRunner do not download / install Python package dependencies in components with `no_deps` parameter. A warning message appears in the execution report file.
-   Pipeline variables and parameters can be mapped during packaging, either with tag name or Databus topic.
-   Connector name, connector type and connector payload format can be mapped during packaging.
-   AI SDK requires the user's consent for collecting telemetry data.

Fixed issues:

-   Pipeline.export() checks the final size of the pipeline package correctly.

## 2.5.1

Fixed issues:

-   Invalid schema $id in pipeline.schema.json caused validation error during pipeline.export() when the rfc3986 package (or JupyterLab) is installed.

## 2.5.0

New features:

-   Command line Pipeline execution is enabled.
-   Component name is restricted to [-a-zA-Z0-9_] characters.
-   The VCAStream class now supports additional image formats when converting a folder of images into an ImageSet input for LocalPipelineRunner.
-   The list of image formats VCAStream class can convert a folder of images into ImageSet input for LocalPipelineRunner is extended. The supported image formats are `Mono8`, `RGB8` (same as `RGB`), `BGR8` (same as `BGR`), `BayerRG8`, `BayerBG8`, `BayerGB8`, `BayerGR8`, `YUV422Packed`, and `YUV422_YUYV_Packed`.
-   ImageSet output can be enabled from a component for previewing on AIIS.
-   Dependencies can be added from a `pyproject.toml` file's project.dependencies section.

Fixed issues:
-   The execution report lists installed packages related to CPU Python components only.
-   The execution report contains the list of installed packages on every run.
-   `Pipeline.export(...)` creates a package with the same package id regardless of pipeline versioning.
-   Python 3.10.x ≤ 3.10.16 - Multiple Vulnerabilities - 3.10.17
-   Python 3.11.x ≤ 3.11.11 - Multiple Vulnerabilities - 3.11.12
-   Python Package: onnx < 1.17.0 - Remote Path Traversal Vulnerability
-   Python Package: Google Protocol Buffers (protobuf) - End of Life Notification (EOL)
-   Character encoding incompatibility on Windows.

Removed features:

-   Running pipelines and components in local execution no longer generates a warning when sqlite3 is imported.

## 2.4.0

New features:

-   New Class `ComponentRunner` introduced for testing Component object before packaging them.
-   `_package_component_dependencies` in `deployment.py` returns a set containing `(name,version)` tuples of all the dependencies.
-   `Pipeline.export(...)` generates a report md file with pipeline information, structure, direct and transitive dependencies, package vulnerabilities and warnings. The report file is placed next to the final generated zip package.
-   LocalPipelineRunner generates a report md file with the execution information, zip folder structure, list of python packages installed, input/output payload counts, and warnings. The report file is placed next to the package.
-   Error is raised when pipeline input variable names are present also in pipeline outputs.
-   VCAStream class can convert a folder of images into ImageSet input for LocalPipelineRunner
-   TimeSeriesStream class can feed a csv file as input into LocalPipelineRunner
-   Dependencies with inline URLs in requirements.txt are downloaded and the URL is removed at package creation

Deprecated features:
-  PythonComponent.add_resources(..) method does NOT exclude hidden files or files in hidden folder when packaging the Pipeline.

Fixed issues:
-  Files from hidden folders can be added to PythonComponent resources, which were excluded in previous versions of AI SDK.
-  Fixing pip report.json character encoding incompatibility on Windows.
-  Python dependencies can be specified with URIs in the `requirements.txt` file and assigned to a Python Component.

## 2.3.0

New features:

-   Optimizing dependency list to reduce package size
-   `Pipeline.export(...)` checks the size of the final generated zip package, throws error if it exceeds the limit of 2.2 GB
-   `PythonComponent` gives warning when TensorFlow dependency is detected
-   Warning about unused dependencies during LocalPipelineRunner execution
-   Incomplete input payload, output or metric does not throw AssertionError anymore; instead, a warning message will be issued about the missing variables

Deprecated features:

Fixed issues:
-   Python 3.10.x ≤ 3.10.14 - Multiple Vulnerabilities - 3.10.15
-   Python 3.11.x ≤ 3.11.9 - Multiple Vulnerabilities - 3.11.10

## 2.2.0

New features:

-   Adding new property of 'batch' to class 'Component'
-   LocalPipelineRunner can be used to run pipeline components with batch input or output
-   Enabled Python versions for using AI SDK is **'>=3.10.0'**. With Python 3.8, `simaticai >=2.2.0` cannot be installed.
-   Enabled Python versions for a `PythonComponent` is **3.10** and **3.11**.
-   Telemetry data is saved in the edge package

Deprecated features:

-   Python **3.8** is removed from supported Python versions.

Fixed issues:

-   Typo in `Boolean` type name

## 2.1.0

New Features:

-   `TensorRTOptimization` class is introduced
-   `ModelConfig` class is updated to include `TensorRTOptimization` instance as `optimization` and to add the config.pbtxt of `GPURuntimeComponent` pipeline step
-   LocalPipelineRunner is able to execute both pipeline configuration and edge packages
-   LocalPipelineRunner gives warnings about output variables so mismatching variable names can be detected
-   `Pipeline.export(...)` method, for directly generating an edge runtime package

Deprecated features:

-   `Pipeline.save(...)` and `deployment.convert_package(...)` should not be used separately, instead `Pipeline.export(...)` should be used.

Fixed issues:

-   Python 3.8.x ≤ 3.8.18 - Multiple Vulnerabilities - 3.8.19
-   Python 3.10.x ≤ 3.10.13 - Multiple Vulnerabilities - 3.10.14
-   Python Package: pip ≤ 23.2.1 - Local Security Bypass Vulnerability - 24.0
-   Python Package: idna < 3.7 - Local Denial of Service Vulnerability - GHSA-jjg7-2v4v-x38h
-   Python Package: onnx ≤ 1.15.0 - Remote Path Traversal Vulnerability - CVE-2024-27318
-   Input variable 'timestamp' is not allowed for Components (Pipeline Steps) as the AI Inference Server always put the message creation timestamp into the payload with the reserved name 'timestamp. Same AssertionError is raised when the user tries to add an input variable with this name.
-   GPURuntime.use_model(..) is able to handle onnx models with different name than 'model.onnx'. The model will be copied into the package with name 'model.onnx'.

## 2.0.0

New features:

-   New GPURuntimeComponent introduced for supporting ONNX models running on GPU enabled AI Inference Server
    -   GPURuntimeComponent can be created with name and version
    -   ONNX model can be added via GPURuntimeComponent.use_model(..)
    -   Default config.pbtxt is created
    -   Specific config.pbtxt can be added via GPURuntimeComponent.use_config(..)
    -   LocalPipelineRunner is able to execute GPURuntimeComponent with
        -   run_component(..), and
        -   run_pipeline(..)
-   The edge package's SHA256 hash is saved in a text file
-   Warning message in case pipeline components use different Python versions
-   Warning message in case no dependencies are added to the pipeline package

Updated features:

-   Component.add_metrics(..) is moved to PythonComponent.add_metrics(..), as GPURuntimeComponent is not able to produce a formatted output.
-   Supported AI Inference Server variable Types are extended with
    -   "UInt8Array", "UInt16Array", "UInt32Array", "UInt64Array",
    -   "Int8Array", "Int16Array", "Int32Array", "Int64Array",
    -   "Float16Array", "Float32Array", "Float64Array",
    -   "ImageSet"

Removed features:

-   Removed function: simaticai.deployment.from_saved_model().
-   Removed module: simaticai.pipeline
-   Removed module: progress.py

Fixed issues:

-   GPU runtime configuration option `max_batch_size` should behave the same for values 0 or 1.

## 1.6.0

New features:

-   Mathilda packages pipeline with image input and output
-   Support source only packages
-   Security fixes
-   Documentation Revamp

## 1.5.0

New features:

-   Version pipeline packages with UUID
-   Binary data type

## 1.4.1

New features:

-   Define custom metrics for a pipeline.
-   Enable adding a description for a pipeline and its elements.
-   Support for binary output from a pipeline or pipeline component.
-   Improved guideline for creating pipeline components.

Deprecated features:

-   Using function simaticai.deployment.from_saved_model() is deprecated. The file format is proprietary and will not be supported in future major versions of AI SDK. Please use explicit calls to add inputs, outputs and the model to the pipeline.

Fixed issues:

-   Unexpected scheme validation error during edge package creation
-   convert_package() includes wheel not supported on AI Inference Server
-   Python 3.8.x ≤ 3.8.15 - Remote Denial of Service Vulnerability - CVE-2022-45061
-   Python Package: certifi 2017.11.05 ≤ 2022.9.24 - Remote Improper Input Validation Vulnerability - GHSA-43fp-rhv2-5gv8

## 1.3.0

New features:

-   Full PEP 508 support in requirements.txt
-   Configure pipeline components to be executed in parallel in multiple instances.

Deprecated features:

-   Using module simaticai.pipeline is deprecated. Please use the source module pipeline provided as part of project template State Identifier.
-   Using AI Model Deployer to convert pipeline configuration packages to edge configuration packages is deprecated.

Fixed issues:

-   Python 3.8.x ≤ 3.8.13 - Open Redirect Vulnerability
-   Python 3.8.x ≤ 3.8.14 - Multiple Vulnerabilities
-   Python Package: joblib ≤ 1.1.0 - Remote Code Execution Vulnerability

## 1.2.0

New features:

-   Define and use pipeline parameters to adapt the behavior of a pipeline at runtime without redeployment.
-   Create Delta Configuration Packages to reduce the upload time for small changes in the Pipeline Package.
-   Streamline the entrypoint of the pipeline with the new entrypoint interface signature.
-   Use input type Object to receive Vision Connector payload via high-performance ZMQ connection.

Fixed issues:

-   `deployment.Component.add_dependencies()` does not duplicate packages in requirements.txt with different letter cases.
-   `deployment.convert_package()` method returns with `pathlib.Path` instead of string representation of the generated zip path.
-   `testing.pipeline_runner.LocalPipelineRunner` and `testing.pipeline_validator.validate_pipeline_dependencies()` can correctly handle components without requirements.txt.

## 1.1.0

New features:

-   Create Edge Configuration Package from a Pipeline Configuration Package.
-   Added generated reference manual.

Fixed issues:

-   Error stack trace is now complete under Windows when using LocalPipelineRunner.
-   deployment.find_dependencies() is not restricted anymore to versioning scheme X.Y.Z
-   LocalPipelineRunner updates pip to required version in the test venv

## 1.0.0

Initial released version.

Main features include:

-   Basic scikit-learn pipeline elements for building machine learning models that process time series of aligned signals.
-   Python API for packaging trained models into pipeline configuration packages to be executed on AI Inference Server.
    -   Supports pipeline configurations with multiple components running in isolated Python environments.
    -   Supports PEP 440 public version identifiers to specify required inference serving environment.
    -   Supports providing required Python packages as wheels.
-   Python API to check availability of required Python packages for AI Inference Server.
-   Python API to drive pipeline configuration packages with test data.
    -   Creates required inference serving environment automatically.
    -   Supports test driving the pipeline as a whole or component-by-component.
    -   Provides a local mock of the logging interface on AI Inference Server.
-   API reference manual.
-   Tested on Linux and Windows.
