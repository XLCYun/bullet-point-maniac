- **Bullet Point 狂人**
  - 让 AI 以 Bullet Point 列表的方式输出内容。可以：
    - 让 AI 输出更结构化
    - 改善 GPT 不讲人话的问题
- **安装**
  - 使用 npx skills 安装：
    ```sh
    npx skills add XLCYun/bullet-point-maniac
    ```

## 使用示例

**用户提问**

推荐系统术语里的 grey sheep，为什么这样叫

### 原始回答

**Grey sheep（灰羊）的「灰」，可以理解为口味跟几个群体都有些重合，却很难稳定地归进任何一群。** 这个比喻让人联想到英语里的 *black sheep*，也就是群体里的异类。推荐系统文献也用 *black sheep* 指口味特别独特、很难找到相似用户的人。 [牛津词典](https://www.oxfordlearnersdictionaries.com/us/definition/english/black-sheep) · [协同过滤综述](https://onlinelibrary.wiley.com/doi/10.1155/2009/421425)

比如，你和科幻迷对几部电影的评分很接近，和推理迷对另外几部的评分也很接近。看看更多评分，两群人都只能猜中你的一部分口味。**基于用户的协同过滤**靠口味相似的人来预测你会喜欢什么，遇到这种用户就很难找到可靠的「邻居」。Claypool 等人在 1999 年的论文里已经用 *gray sheep* 描述了这种情况。 [Claypool 等人的论文](https://ftp.cs.wpi.edu/pub/techreports/pdf/99-16.pdf#page=3)

### 使用 Bullet Point 狂人后的效果（改写示例）

- **Grey Sheep（灰羊）**指的是口味跟很多群体都有点像，但跟哪个群体都不太像的人。
- 举个例子，你是一个电影爱好者。
  - 有些电影，你的评分和科幻迷高度一致。
  - 有些电影，你的评分和推理迷高度一致。
  - 但无论哪一群人，都只能猜中你的一部分口味。
- 推荐系统中有两种比较特殊的用户。
  - **Black Sheep（黑羊）**：口味非常独特，很难找到相似的用户。
  - **Grey Sheep（灰羊）**：能找到一些相似的用户，但相似程度不稳定。
- 为什么这会给推荐系统带来困难？
  - 基于用户的协同过滤，依靠口味相似的人预测你喜欢什么。
  - 灰羊用户很难找到可靠的「邻居」。
- 术语来源
  - 英语里的 *black sheep* 指群体中的异类。[牛津词典](https://www.oxfordlearnersdictionaries.com/us/definition/english/black-sheep)
  - Claypool 等人在 1999 年的论文中已经使用了 *gray sheep* 这个术语。[论文原文](https://ftp.cs.wpi.edu/pub/techreports/pdf/99-16.pdf#page=3)
