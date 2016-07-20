Welcome to the Pong wiki!

pong 코드 중에서
  
def discount_rewards(r):  
  """ take 1D float array of rewards and compute discounted reward """  
  discounted_r = np.zeros_like(r)  
  running_add = 0  
  for t in reversed(xrange(0, r.size)):  
    if r[t] != 0: running_add = 0 # reset the sum, since this was a game boundary (pong specific!)  
    running_add = running_add * gamma + r[t]  
    discounted_r[t] = running_add  
  return discounted_r  
이 부분이 이해가 잘 안가네요. discount reward를 구하는 함수라는 것은 이름을 통해서 알겠는데 for 문 이후부터 이것을 어떻게 해서  
구할 수 있고, 그 방법에 대한 motivation이 잘 와닿지가 않습니다. -김성우