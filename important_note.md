There is one thing that I have done a bit differently from the instructions. The thing is that the instruction says to use Linux/X86_64, while I used Linux/ARM64 (see [21_ecs_linuxARM64_task.png](./21_ecs_linuxARM64_task.png)).

The reason for that is that I used ghcr.io/huggingface/text-embeddings-inference:cpu-arm64-1.10 as my image for the CPU. This image is using aarch64 as a platform, not a x86_64. That's why I had to change it there as well.

See here for more: https://github.com/huggingface/text-embeddings-inference/pkgs/container/text-embeddings-inference.
