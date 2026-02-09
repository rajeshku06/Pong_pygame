# Pong_pygame
import pygame # type: ignore
import random
import os


# Initialize Pygame and mixer for sound
pygame.init()
pygame.mixer.init()

# Set up display
WIDTH, HEIGHT = 800, 600
win = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Pong Game")

# Colors
WHITE = (255, 255, 255)
BLACK = (0, 0, 0)

# Game variables
ball_speed_x = 7 * random.choice((1, -1))
ball_speed_y = 7 * random.choice((1, -1))
player_speed = 0
opponent_speed = 7

# Game objects
ball = pygame.Rect(WIDTH // 2 - 15, HEIGHT // 2 - 15, 30, 30)
player = pygame.Rect(WIDTH - 20, HEIGHT // 2 - 70, 10, 140)
opponent = pygame.Rect(10, HEIGHT // 2 - 70, 10, 140)

# Score tracking
player_score = 0
opponent_score = 0
font = pygame.font.Font(None, 36)

# Load sounds

pygame.mixer.music.load(r"C:\Users\rajes\Desktop\game project\Audio\Background music 2.mp3")




pygame.mixer.music.set_volume(0.5)  #Adjust volume if needed
pygame.mixer.music.play(-1)   #-1 means the music will loop indefinitely

hit_sound = pygame.mixer.Sound(r"C:\Users\rajes\Desktop\game project\Audio\hit sound.mp3")

score_sound = pygame.mixer.Sound(r"C:\Users\rajes\Desktop\game project\Audio\score sound.mp3")  



# Function to reset the ball
def ball_restart():
    global ball_speed_x, ball_speed_y
    ball.center = (WIDTH // 2, HEIGHT // 2)
    ball_speed_y *= random.choice((1, -1))
    ball_speed_x *= random.choice((1, -1))

# Main game loop
def game_loop():
    global ball_speed_x, ball_speed_y, player_speed, opponent_speed, player_score, opponent_score

    clock = pygame.time.Clock()
    running = True

    while running:
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
            
            # Player controls
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_UP:
                    player_speed = -7
                if event.key == pygame.K_DOWN:
                    player_speed = 7
            if event.type == pygame.KEYUP:
                if event.key == pygame.K_UP or event.key == pygame.K_DOWN:
                    player_speed = 0

        # Move the player paddle
        player.y += player_speed
        if player.top <= 0:
            player.top = 0
        if player.bottom >= HEIGHT:
            player.bottom = HEIGHT

        # Move the opponent paddle (AI)
        if opponent.top < ball.y:
            opponent.y += opponent_speed
        if opponent.bottom > ball.y:
            opponent.y -= opponent_speed
        if opponent.top <= 0:
            opponent.top = 0
        if opponent.bottom >= HEIGHT:
            opponent.bottom = HEIGHT

        # Move the ball
        ball.x += ball_speed_x
        ball.y += ball_speed_y

        # Ball collision with top/bottom
        if ball.top <= 0 or ball.bottom >= HEIGHT:
            ball_speed_y *= -1

        # Ball collision with paddles
        if ball.colliderect(player) or ball.colliderect(opponent):
            pygame.mixer.Sound.play(hit_sound)  #Play hit sound
            ball_speed_x *= -1

        # Scoring
        if ball.left <= 0:
            player_score += 1
            pygame.mixer.Sound.play(score_sound)   #Play score sound
            ball_restart()
        if ball.right >= WIDTH:
            opponent_score += 1
            pygame.mixer.Sound.play(score_sound)   #Play score sound
            ball_restart()

        # Fill screen with black
        win.fill(BLACK)

        # Draw paddles and ball
        pygame.draw.rect(win, WHITE, player)
        pygame.draw.rect(win, WHITE, opponent)
        pygame.draw.ellipse(win, WHITE, ball)
        pygame.draw.aaline(win, WHITE, (WIDTH // 2, 0), (WIDTH // 2, HEIGHT))

        # Display score
        player_text = font.render(f"{player_score}", True, WHITE)
        win.blit(player_text, (WIDTH // 2 + 20, 20))

        opponent_text = font.render(f"{opponent_score}", True, WHITE)
        win.blit(opponent_text, (WIDTH // 2 - 40, 20))

        # Update display
        pygame.display.flip()

        # Frame rate
        clock.tick(60)

    pygame.quit()

if __name__ == "__main__":
    game_loop()
