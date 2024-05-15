### IPA Configuration Parameters

### ipa_starts_at
- **Description**: Sets the starting point of the IPA process as a fraction of the animation timeline. Lower values start the process earlier, allowing for longer interpolation and smoother transitions. Higher values focus on the later parts, reducing computation time.
- **Range**: 0.0 to 1.0
- **Default**: 0.0
- **Step**: 0.01

| Value Range       | Pros                                      | Cons                                               |
|-------------------|-------------------------------------------|----------------------------------------------------|
| **Lower (0.0)**   | More time for interpolation; smoother transitions | Longer computation; may include less relevant frames |
| **Higher (1.0)**  | Focuses on later part of animation; reduces computation | May miss early frames; less smooth transitions      |

### ipa_ends_at
- **Description**: Defines the ending point of the IPA process. Lower values end the process sooner, focusing on early segments, while higher values extend it for smoother transitions.
- **Range**: 0.0 to 1.0
- **Default**: 1.0
- **Step**: 0.01

| Value Range       | Pros                                      | Cons                                               |
|-------------------|-------------------------------------------|----------------------------------------------------|
| **Lower (0.0)**   | Focuses on specific segment; reduces computation | Ends interpolation sooner; less smooth effects      |
| **Higher (1.0)**  | Smoother transitions; captures more detail | Increased computation; may include unnecessary frames |

### ipa_weight_type
- **Description**: Specifies the interpolation method for weights. Different types provide varying levels of smoothness and natural motion.
- **Options**: Linear, Ease-in, Ease-out, Ease-in-out

| Interpolation Type | Pros                                      | Cons                                               |
|--------------------|-------------------------------------------|----------------------------------------------------|
| **Linear**         | Simple and predictable; consistent rate of change | Lacks smoothness; less natural                      |
| **Ease-in**        | Natural acceleration; smooth start        | Abrupt end; not suitable for uniform motion         |
| **Ease-out**       | Natural deceleration; smooth end          | Abrupt start; not suitable for uniform motion       |
| **Ease-in-out**    | Smooth and natural; balanced              | Complexity; slightly more computationally intensive |

### ipa_weight
- **Description**: Determines the influence of the interpolation on the frames. Adjusting this value changes the strength of the interpolation effect.
- **Range**: 0.0 to 2.0
- **Default**: 1.0
- **Step**: 0.01

| Value Range       | Pros                                      | Cons                                               |
|-------------------|-------------------------------------------|----------------------------------------------------|
| **Lower (0.0)**   | Subtle influence; preserves original frames; reduced artifacts | Less noticeable effects; limited smoothing          |
| **Default (1.0)** | Balanced influence; versatile; effective smoothing | Moderate risk of artifacts                          |
| **Higher (2.0)**  | Strong influence; enhanced smoothing; noticeable effects | Risk of over-interpolation; alteration of original frames |

### ipa_embeds_scaling
- **Description**: Chooses the scaling method for embeddings, affecting how different embeddings are combined and scaled.
- **Options**: V only, K+V, K+V w/ C penalty, K+mean(V) w/ C penalty

| Method                      | Pros                                      | Cons                                               |
|-----------------------------|-------------------------------------------|----------------------------------------------------|
| **V only**                  | Simplicity; focused scaling               | Limited information; less flexibility              |
| **K+V**                     | Richer information; balanced approach      | Increased complexity; potential overhead           |
| **K+V w/ C penalty**        | Controlled scaling; enhanced flexibility  | Complexity; parameter tuning                        |
| **K+mean(V) w/ C penalty**  | Stabilized scaling; controlled and balanced | High complexity; computation and tuning             |

### ipa_noise_strength
- **Description**: Controls the amount of noise applied during interpolation, affecting the randomness and variation in the animation.
- **Range**: 0.0 to 1.0
- **Default**: 0.3
- **Step**: 0.01

| Value Range       | Pros                                      | Cons                                               |
|-------------------|-------------------------------------------|----------------------------------------------------|
| **Lower (0.0)**   | Minimal noise; preserves original detail; stability | Less natural variation; limited enhancement        |
| **Default (0.3)** | Balanced noise level; versatile; enhances transitions | Moderate risk of artifacts                          |
| **Higher (1.0)**  | Enhanced natural variation; masks imperfections; dynamic effects | Risk of over-noising; potential artifacts; distortion |

### use_image_for_noise
- **Description**: Determines if an image is used as the source for noise, adding natural variation to the noise pattern.
- **Options**: True, False
- **Default**: False

| Option      | Pros                                      | Cons                                               |
|-------------|-------------------------------------------|----------------------------------------------------|
| **False**   | Simplicity; consistency; predictable output | Less natural; limited customization                 |
| **True**    | Natural variation; customizable noise; enhanced detail | Complexity; inconsistent results; potential artifacts |

### type_of_noise
- **Description**: Specifies the type of noise applied during interpolation, providing different visual effects.
- **Options**: Fade, Dissolve, Gaussian, Shuffle

| Noise Type | Pros                                      | Cons                                               |
|------------|-------------------------------------------|----------------------------------------------------|
| **Fade**   | Smooth transitions; softens edges; versatile | Less dramatic; subtle effects                       |
| **Dissolve** | Unique visual effect; blends frames; creative applications | Potential artifacts; less natural                   |
| **Gaussian** | Natural appearance; randomization; widely used | Uniform distribution; potential overuse             |
| **Shuffle** | Dynamic effect; unique patterns; effective masking | Potential for chaos; less predictable               |

### noise_blur
- **Description**: Adjusts the blur level of the noise, affecting the smoothness and clarity of the noise texture.
- **Range**: 0 to 32
- **Default**: 0
- **Step**: 1

| Value Range       | Pros                                      | Cons                                               |
|-------------------|-------------------------------------------|----------------------------------------------------|
| **Lower (0-10)**  | Sharp noise; preserves detail; less computational load | Potential harshness; less natural                   |
| **Default (0)**   | Balanced approach; flexibility            | Neutral effect                                     |
| **Higher (10-32)**| Smooth noise; reduces artifacts; enhanced aesthetics | Loss of detail; increased computational load; over-smoothing |