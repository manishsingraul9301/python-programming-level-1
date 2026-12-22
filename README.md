
import string

def count_words(sentence):
    return len(sentence.split())

def longest_word(sentence):
    words = sentence.split()
    if not words:
        return "No words found"
    words = [w.strip(string.punctuation) for w in words]
    return max(words, key=len)

def reverse_sentence(sentence):
    return sentence[::-1]

def is_prime(number):
    if number <= 1:
        return False
    for i in range(2, int(number ** 0.5) + 1):
        if number % i == 0:
            return False
    return True

def main():
    sentence = input("Enter a sentence: ")
    number = int(input("Enter a number: "))

    print("\n--- RESULTS ---")
    print("Word Count:", count_words(sentence))
    print("Longest Word:", longest_word(sentence))
    print("Reversed Sentence:", reverse_sentence(sentence))

    if is_prime(number):
        print(number, "is a Prime Number")
    else:
        print(number, "is not a Prime Number")

if __name__ == "__main__":
    main()
