Qwen2_5_(1_5B)_SFT.ipynb (SFT): huấn luyện mô hình Qwen2.5 1.5B bằng phương pháp SFT (Supervised Fine-Tuning).

Qwen2-5-(1-5B)-DPO.ipynb (DPO): fine-tune mô hình Qwen2.5 1.5B bằng phương pháp DPO (Direct Preference Optimization)

Ppo-runpod (PPO).ipynb:train mô hình bằng phương pháp PPO (Proximal Policy Optimization)

Reward-model (Reward Model).ipynb: huấn luyện mô hình đánh giá (Reward Model) để so sánh phản hồi chosen vs rejected trong bài toán RLHF.

create_dataset.ipynb: tải tập train và test trên huggingface

preprocessing.ipynb: preprocess dataset

ppo_pairwise_for_human_eval.ipynb: tạo cặp chosen-rejected chuẩn bị cho llm đánh giá, tạo dữ liệu train DPO và reward model

judge_(gemini2.0-flash).ipynb: file llm as judge, đánh giá cặp chosen rejected và đánh giá win rate các model so với reference

generate_responses.ipynb: file dùng vllm sinh response cho các model
